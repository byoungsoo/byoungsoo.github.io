---
slug: bedrock
author: Bys
categories:
- cloud
date: '2026-10-10 01:00:00'
keywords: tpm rpm bedrock quota
tags:
- tpm rpm bedrock quota
title: AWS Bedrock Quota (TPM / RPM) & Monitoring
draft: true
---

## 1. [Service Quota: RPM, TPM](https://docs.aws.amazon.com/general/latest/gr/bedrock.html#limits_bedrock)  
Bedrock에는 추론 엔드포인트가 두 개 (Bedrock runtime, Bedrock mantle) 있고, 쿼터도 서로 독립적으로 적용된다. 여기서는 Bedrock Runtime 에 대한 쿼터다. 

- RPM: Requests per minute
- TPM: Tokens per minute
- TPD: Tokens per day

Bedrock 서비스 쿼터에서 RPM/TPM 은 요청과 토큰의 한도를 설정한다. RPM/TPM은 모두 계정별, 리전별, 모델별, 호출방식별(Global CRIS, 리전 CRIS) 따라 달라질 수 있다. 


| 모델 | 호출 방식 | Model ID | apne2 TPM | use1 TPM | RPM |
|---|---|---|---|---|---|
| Opus 5.5 | Global CRIS | `global.anthropic.claude-opus-5-5` | 30,000,000 | 30,000,000 | 쿼터 없음 |
| Opus 5.5 | 리전 CRIS | `us.anthropic.claude-opus-5-5` | – | 30,000,000 | 쿼터 없음 |
| Opus 5 | 단일 리전 On-demand | `anthropic.claude-opus-5` | 15,000,000 | – | 쿼터 없음 |
| Sonnet 5.5 | Global CRIS | `global.anthropic.claude-sonnet-5-5` | 6,000,000 | 6,000,000 | 쿼터 없음 |

---

maxTokens을 너무 많이 잡게 되는 경우 TPM 쿼터에서 maxTokens 만큼 예약을 잡아버려서 처리되는 동안 다른 요청에서 Throttling 이 발생할 수 있음

```
maxTokens = 32,000
- 입력 토큰 + maxTokens 를 출력 토큰이 생성되기 전에 예약

TPM 쿼터 100,000
┌──────────────────────────────────────────────────────────────┐
│ 요청A 34,000 (예약) │ 요청B 34,000 (예약) │ 요청C 34,000 ✗   │
│ ██████████████████ │ ██████████████████ │ 남은 32,000 < 34,000│
└──────────────────────────────────────────────────────────────┘
                                             → 요청C: 429 Throttling!

A와 B는 실제로 500토큰만 답하고 끝나는데도, 처리되는 동안 34,000씩 묶여 있어서 동시에 2건밖에 못 받음
```
- Converse API는 maxTokens를 생략하면 모델 최대값으로 예약합니다. 그래서 반드시 명시해야 합니다.


<br>

## 2. [Service Tier](https://aws.amazon.com/ko/bedrock/service-tiers/)  
토큰이 쿼터에 도달하면 429: ThrottlingException 발생한다. Throttling 이 없는 경우에는 서비스 티어의 성능과 정책이 적용된다. 베드락 서비스의 경우 Priority, Standard, Flex, Reserved 티어가 존재한다. 
스로틀링 리스크를 줄이기 위해서는 Priority 를 사용하고, 개발/테스트 환경에서는 Flex 티어를 사용하는것이 좋다.  

| 티어 | Standard 대비 |
|---|---|
| **Priority** | **1.75배** (75% 할증) |
| **Standard** | 1배 (기준) |
| **Flex** | **0.5배** (50% 할인) |
| Batch | 0.5배 (일부 모델) |

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="ap-northeast-2")

resp = client.converse(
    modelId="<모델 ID 또는 inference profile ID>",
    messages=[{"role": "user", "content": [{"text": "안녕?"}]}],
    inferenceConfig={"maxTokens": 1024},
    serviceTier={"type": "priority"},   # "priority" | "default" | "flex" | "reserved"
)
```

<br>

## 3. [Bedrock Monitoring](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-agents-cw-metrics.html)  

`RPM Monitoring` 
```json
{
    "view": "timeSeries",
    "stacked": false,
    "region": "us-east-1",
    "stat": "Sum",
    "period": 60,
    "title": "Opus 5.5 RPM / Throttles / Errors",
    "metrics": [
        [ "AWS/Bedrock", "Invocations", "ModelId", "us.anthropic.claude-opus-5-5", { "id": "m1", "label": "RPM (Accepted requests)" } ],
        [ ".", "InvocationThrottles", ".", ".", { "id": "m2", "label": "Throttles (429)" } ],
        [ ".", "InvocationClientErrors", ".", ".", { "id": "m3", "label": "Client Errors" } ],
        [ ".", "InvocationServerErrors", ".", ".", { "id": "m4", "label": "Server Errors" } ]
    ],
    "yAxis": {
        "left": {  
            "min": 0
        }
    }
}
```
쿼터 초과 거절에 대해서는 InvocationClientErrors로 잡히는 경우도 있음

<br>


`TPM Monitoring`  
출력 토큰의 경우 모델별로 Burndown rate 에 따라 가중치가 달라질 수 있다. (bedrock-mantle 엔드포인트 모델은 입력 토큰, 출력 토큰에 대한 쿼터가 별도로 있어 burndown rate가 존재하지 않는다)
```json
{
    "view": "timeSeries",
    "stacked": false,
    "region": "us-east-1",
    "stat": "Sum",
    "period": 60,
    "title": "Opus 5.5 TPM 구성 (us. CRIS)",
    "metrics": [
        [ "AWS/Bedrock", "EstimatedTPMQuotaUsage", "ModelId", "us.anthropic.claude-opus-5-5", { "id": "m4", "label": "TPM (EstimatedTPMQuotaUsage)" } ],
        [ { "expression": "FILL(m3,0) * 10", "label": "Output × 10 (Burndown)", "id": "e2" } ],
        [ { "expression": "FILL(m2,0)", "label": "CacheWrite", "id": "e3" } ],
        [ { "expression": "FILL(m1,0)", "label": "Input", "id": "e4" } ],
        [ "AWS/Bedrock", "InputTokenCount",           "ModelId", "us.anthropic.claude-opus-5-5", { "id": "m1", "visible": false } ],
        [ "AWS/Bedrock", "CacheWriteInputTokenCount", "ModelId", "us.anthropic.claude-opus-5-5", { "id": "m2", "visible": false } ],
        [ "AWS/Bedrock", "OutputTokenCount",          "ModelId", "us.anthropic.claude-opus-5-5", { "id": "m3", "visible": false } ]
    ],
    "yAxis": { "left": { "min": 0 } }
}
```

## 4. []()  

## 5. Trouble shooting

#### 1. 429: ThrottlingException
- 쿼터 증설
- maxTokens 조정
- 호출 방식 분리


#### 2. 503
- AWS Bedrock capacity 부족




---

## 📚 References

[1] **Capacity and Performance**. 
- https://docs.aws.amazon.com/bedrock/latest/userguide/capacity-limits-cost-optimization.html

[2] **How tokens are counted in Amazon Bedrock**. 
- https://docs.aws.amazon.com/bedrock/latest/userguide/quotas-token-burndown.html

[3] **Monitor bedrock-runtime inference using CloudWatch metrics**. 
- https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html