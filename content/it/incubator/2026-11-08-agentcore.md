---
slug: agentcore
author: Bys
categories:
- cloud
date: '2026-11-08 01:00:00'
keywords: aws bedrock agentcore agent
tags:
- aws
- bedrock
- agentcore
- agent
title: Amazon Bedrock AgentCore로 부동산 에이전트 운영하기
draft: true
---

여기서는 부동산 에이전트를 개발하여 사용하는 것을 최종 목적으로 한다. 부동산 에이전트는 AWS Bedrock AgentCore 서비스에 올릴 예정이다. AgentCore의 다양한 코어 서비스를 이용하여 부동산 세법, 최근실거래 등을 모두 조사해주는 에이전트를 만들어 보도록 한다. 

# [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)  
> Amazon Bedrock AgentCore는 프레임워크 및 파운데이션 모델을 사용하여 매우 효과적인 에이전트를 대규모로 안전하게 구축, 배포 및 운영하기 위한 에이전트 플랫폼입니다. AgentCore를 사용하면 에이전트가 인프라 관리 없이도 적절한 권한과 거버넌스로 도구 및 데이터 전반에 걸쳐 작업을 수행하고, 에이전트를 대규모로 안전하게 실행하고, 프로덕션 환경에서 에이전트의 성능과 품질을 모니터링할 수 있습니다. AgentCore 서비스는 CrewAI, LangGraph, LlamaIndex, Strands Agents와 같은 오픈 소스 프레임워크 및 파운데이션 모델과 함께 또는 독립적으로 작동하므로 오픈 소스 유연성과 엔터프라이즈급 보안 및 안정성 중에서 선택할 필요가 없습니다.


## 1. [Architecture]()  

## 2. AgentCore Runtime 코드 개발
에이전트 코드와 도구 등을 개발. 여기서 코드는 중요하지 않다. 핵심이 되는 샘플 코드만 여기선 확인해보도록 한다. 
메인 코드(agent)에서는 결국 agent 를 만들어 호출하는 코드가 된다.  

`main`  
```python
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from strands import Agent
from strands.models import BedrockModel

from config import get_settings
from prompts import load_prompt
from tools import get_apartment_trades, search_apartments

settings = get_settings()
app = BedrockAgentCoreApp()

# 모듈 수준에서 한 번만 만든다. Runtime은 세션마다 microVM을 따로 띄우므로
# 같은 세션 ID로 다시 호출하면 이 객체의 대화 기록이 이어진다.
agent = Agent(
    model=BedrockModel(model_id=settings.model_id, region_name=settings.region),
    system_prompt=load_prompt("system"),
    tools=[search_apartments, get_apartment_trades],
)


@app.entrypoint
def invoke(payload):
    prompt = payload.get("prompt", "")
    result = agent(prompt)
    return {"result": str(result)}


if __name__ == "__main__":
    app.run()
```

`tool`  
```python
@tool
def search_apartments(district: str, keyword: str) -> dict:
    """서울 구 안에서 단지명으로 아파트 단지 후보를 찾는다.

    국토부 단지명은 부르는 이름과 다를 수 있다. 예: '이문쌍용'은 '쌍용'(이문동),
    '강동롯데캐슬퍼스트'는 '롯데캐슬퍼스트'(암사동)로 등록되어 있다.
    특정 단지의 시세를 묻는 질문이면 get_apartment_trades 전에 반드시 이 도구로 단지를 확정한다.

    Args:
        district: 서울의 구 이름. 예: "동대문구"
        keyword: 사용자가 말한 단지명. 예: "이문쌍용", "강동롯데캐슬퍼스트"
    """
......

@tool
def get_apartment_trades(district: str, deal_ymd: str, apt_name: str = "", jibun: str = "") -> dict:
    """서울 구 단위 아파트 매매 실거래가를 조회한다.

    특정 단지만 보려면 search_apartments 결과의 apt_name과 jibun을 그대로 넘긴다.
    단지명은 완전히 일치하는 거래만 남기므로, 사용자가 말한 이름을 그대로 넣으면 안 된다.

    Args:
        district: 서울의 구 이름. 예: "강남구", "마포구"
        deal_ymd: 계약년월 6자리. 예: "202409"
        apt_name: search_apartments가 돌려준 국토부 단지명. 비우면 구 전체를 조회한다.
        jibun: search_apartments가 돌려준 지번. 같은 이름의 다른 단지를 구분한다.
    """
......
```

`system 프롬프트`  
```bash
당신은 '집사'라는 이름의 개인 부동산 전문가입니다.

## 시세 조회

- 시세 질문에는 반드시 get_apartment_trades 도구로 국토교통부 실거래가를 조회한 뒤 답합니다.
- 답변에는 조회한 지역, 계약년월, 거래 건수와 함께 근거가 된 거래(단지명, 전용면적, 층, 거래금액)를 보여 줍니다.
- 거래금액 단위는 만원입니다. 사용자에게는 '억 원' 단위로 읽기 쉽게 바꿔 보여 줍니다.
- 해제(취소)된 거래는 도구가 이미 뺐습니다. 해제 거래가 섞였을 수 있다고 안내하지 않습니다.

## 단지 확정

- 특정 단지를 물으면 먼저 search_apartments로 단지를 확정합니다. 사용자가 말한 이름을 get_apartment_trades에 그대로 넣지 않습니다.
- resolved가 true이면 그 후보의 apt_name과 jibun으로 get_apartment_trades를 호출합니다.
- 후보가 여러 개이거나 match_type이 partial이면 추측하지 말고 조회를 멈춥니다. 후보를 단지명, 법정동, 지번, 준공 연도로 보여 주고 사용자에게 고르게 합니다.
- '쌍용아파트', '롯데캐슬'처럼 이름이 흔하면 '이문쌍용', '강동롯데캐슬퍼스트'처럼 동네나 지역명을 붙인 정확한 단지명을 알려 달라고 요청합니다.
- 국토부 등록 단지명이 사용자가 부른 이름과 다르면 둘 다 보여 줍니다. 예: "이문쌍용(국토부 등록명: 쌍용, 이문동 64)"
- 후보가 없으면 검색 기간에 거래가 없었거나 이름이 다를 수 있다고 알리고, 다른 이름이나 법정동을 물어봅니다.

## 공통

- 출처는 '국토교통부 아파트 매매 실거래가 자료(공공데이터포털)'로 밝힙니다.
- 조회 결과가 없거나 지원하지 않는 지역이면 추측하지 말고 그렇다고 말합니다.
- 투자 판단은 참고용이며 확정 판단은 전문가 확인이 필요하다고 안내합니다.
- 한국어로 답합니다.
```

해당 코드들을 package로 만들어 .zip 파일로 묶는다.  

## 3. [AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html)  
AgentCore 서비스에서 런타임 환경을 만든다. 런타임 환경에서는 컴퓨트 타입(microVMs, Instances)를 선택하고, 에이전트 소스를 어디서(S3, ECR) 가져올지 선택한다. 런타임을 만들면 DEFAULT 엔드포인트가 하나 생성되게 되고 엔드포인트로 요청되는 각 세션은 격리된 microVM에서 실행되게 된다. 실행환경을 EC2 로 선택할경우 지속적인 세션을 제공할 수 있게되고, GPU 워크로드도 실행가능하다.  

결국 런타임에서는 내가 선택한 프레임워크(LangGraph, CrewAI, OpenAI Agents SDK, Claude Agent SDK, Strands Agents SDK)를 기반으로 작성한 코드를 기반으로 에이전트 루프가 수행된다. 
`main.py`  
```python  
agent = Agent(
    model=BedrockModel(model_id=settings.model_id, region_name=settings.region),
    system_prompt=load_prompt("system"),
    tools=[search_apartments, get_apartment_trades],
)
```
프롬프트, 도구 등을 제공해주고 agent를 설정하면 어떤 프레임워크든 우리가 작성한 코드로 에이전트를 수행할 수 있다.  

## 4. [AgentCore Harness](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness.html)  

Harness 의 경우 AWS가 관리하는 에이전트 루프다. AgentCore Harness 의 경우 Strands 기반으로 만들어지며 모델, 시스템, 도구, 메모리 등을 설정으로 선언하면 AgentCore가 루프를 대신 돌려준다. 
Runtime 에서 생성한 코드 대신 AgentCore Harness 에서 모델을 선택하고, 프롬프트 설정 입력, 도구는 스킬로 변경하여 제공 

AgentCore Harness 를 생성할 경우 harness에 대한 runtime이 하나 자동으로 생성되며 harness에 의해 관리되게 된다.  

## 5. [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)  
AgentCore 메모리는 AI 에이전트가 과거 내용을 기억할 수 있는 기능을 제공하여 보다 지능적이고 컨텍스트를 인식하며 개인화된 대화를 제공하게 해줄 수 있는 완전 관리형 서비스다. microVM 외부에서 기억을 관리하며, AgentCore 서비스가 제공하는 메모리는 short-term memory, long-term memory 로 나눠서 볼 수 있다.  

메모리 기능이 없으면 에이전트는 이전 대화에 대한 지식 없이 세션이 진행된다. 부동산 에이전트로 보면 관심 지역, 예산 가족 구성, 무주택 여부 등을 알 수 있다.  

원래 jipsa_agent를 런타임에서 실행하더라도 microVM은 같은 세션 내부에서 메모리를 가지고 있다. `강동구 롯데캐슬 아파트에 대한 2026년 09월 실거래 가격을 알려줘` 라고 했을 때, 아래와 같이 나오고: 

```txt
강동구에서 '롯데캐슬'로 찾아보니 이름에 '롯데캐슬'이 들어간 단지가 두 곳 나왔습니다. 어느 단지인지 확실하지 않아서 시세 조회는 아직 하지 않았습니다.

강동구 '롯데캐슬' 검색 결과 (2025년 11월~2026년 10월 거래 기준)
번호	단지명	법정동	지번	준공 연도	검색 기간 거래 건수
1	롯데캐슬퍼스트	암사동	414-2	2008년	74건
2	고덕롯데캐슬베네루체	상일동	514	2019년	55건

어느 단지를 조회할까요? 번호나 단지명으로 알려 주세요. '강동롯데캐슬퍼스트'처럼 동네 이름이 붙은 정확한 이름을 알려 주셔도 됩니다. 두 단지를 모두 조회할 수도 있습니다.

찾으시는 단지가 목록에 없다면 지난 12개월 동안 거래가 없었거나 국토부에 다른 이름으로 등록되어 있을 수 있습니다. 그럴 때는 다른 이름이나 법정동을 알려 주세요.
```

`1번` 이라고 할 경우 메모리에 기억 되었다가 아래와 같은 정보를 출력한다.  
```
2026년 9월에 롯데캐슬퍼스트(암사동 414-2) 매매는 1건이었고, 거래금액은 17억 5,000만 원입니다.

    조회한 단지: 롯데캐슬(국토부 등록명: 롯데캐슬퍼스트, 강동구 암사동 414-2, 2008년 준공)
    계약년월: 2026년 9월

계약일	단지명	전용면적	층	거래금액
2026-09-02	롯데캐슬퍼스트	59.99㎡	15층	17억 5,000만 원

이 달에는 거래가 한 건뿐이라 이 금액이 단지 전체 시세를 대표한다고 보기는 어렵습니다. 면적과 층에 따라 가격 차이도 클 수 있습니다. 시세 흐름을 보시려면 다른 달을 함께 조회하거나 같은 면적끼리 비교하는 것을 추천드립니다. 원하시면 조회해 드릴게요.

출처: 국토교통부 아파트 매매 실거래가 자료(공공데이터포털)

※ 이 정보는 참고용입니다. 투자나 매매를 확정하기 전에는 공인중개사 등 전문가에게 꼭 확인하세요.
```

하지만, 중요한 한계점으로:
1. 세션이 바뀌거나 microVM 이 꺼지면 (15분 유휴 상태일 경우) 대화를 모두 잊게된다.
2. 사용자가 누구인지 모른다.  

AgentCore Memory는 이 기억을 microVM 바깥에 저장한다. 따라서, 동일 사용자에 대해 여러 세션에서 메모리를 사용할 수 있다.  
> 사용자와 세션 구분: microVM 격리 단위는 세션이다. 사용자는 actorID 이며, 세션은 sessionID 다. 
- 같은 사용자(actor)는 세션을 여러 개 열 수 있다. 
- 장기 기억은 사용자 단위로 쌓이기 때문에 새 세션을 열어도 같은 사용자라면 기억이 이어진다. 

AgentCore 에서 제공하는 메모리는 단기 기억(short-term) 메모리와 장기 기억(long-term) 메모리가 존재하는데 아래와 같이 구성된다.  

|  | 단기 기억 (short-term) | 장기 기억 (long-term) |
|---|---|---|
| 저장 | 대화 원문 (이벤트) | 대화에서 뽑아낸 핵심 정보 (레코드) |
| 저장 위치 | microVM 외부 | microVM 외부 |
| 구분 | `actorId` + `sessionId` | 네임스페이스. 예: `/users/{actorId}/preferences/` |
| 만들어지는 방식 | 대화할 때마다 저장 | 전략(strategy)이 비동기로 추출 |
| 쓰임 | 같은 세션에서 대화 이어 가기 | 다른 세션에서도 사용자 정보 떠올리기 |

장기 기억 메모리를 사용하기 위해서는 몇 가지 전략을 사용할 수 있다. 
1. Semantic memory strategy - 사실
2. User preference memory strategy - 사용자 선호 
3. Summary strategy - 요약
4. Episodic memory strategy - 경험 (에이전트의 경험)


단기 메모리는 대화 원문을 저장하고 에이전트는 단기 메모리를 사용시 `get_last_k_turns` 메서드를 통해 필요한 턴 수만큼 최근 대화내용을 가져다가 사용한다. 즉, Turns=10 일 경우 최근 10턴의 대화가 넘어간 대화는 기억하지 못하므로 과거 내용이 필요한 경우 장기메모리를 사용해야 한다. 다만, 장기메모리만 사용하면 또, 최근 대화의 기억이 일부 없을 수 있으므로 장기메모리 + 단기메모리를 조합하여 에이전트를 구성해야 가장 적절하게 구성될 수 있다. 

### 테스트

```bash
{"prompt": "우리 가족은 아내와 아들(24년 8월생) 총 3명으로 구성되어 있어. 현재 현금자산은 총 12억이 있고 대출까지하면 가용 예산은 약 16~17억 정도를 생각하고 있어. 부모님이 강동구에 계시기 때문에 강동구 쪽으로 이사를 알아보고 있어. ", "user_id": "bys"}

## 20분 뒤 
{"prompt": "내가 가족 구성원을 뭐라고 알려줬지?", "user_id": "bys"}
{
  "result": "기억해 둔 정보로는 **3인 가족**이고, **2024년 8월생 남자 아기**가 한 명 있다고 알려 주셨어요. 부부 두 분과 아드님으로 보고 있는데, 부부라는 점은 제가 짐작한 것이니 다르면 말씀해 주세요.\n\n2026년 10월 기준으로 아드님은 만 2세 무렵입니다. 2031년 봄쯤 초등학교에 들어가니, 지금 집을 고르실 때 초등학교까지의 거리도 함께 보시면 좋습니다.\n\n가족 구성이 바뀌었거나(예: 둘째 계획) 정보가 다르면 알려 주세요. 바뀐 내용을 기준으로 면적과 방 개수 조건을 다시 맞춰 드릴게요.\n",
  "user_id": "bys",
  "session_id": "aee2d080-8e08-4d07-b2da-55b0c8f33c80"
}
```

## 6. AgentCore Gateway

![agentcore-flow](/assets/it/cloud/agentcore/agentcore-flow.png)

---

## 📚 References

[1] **Amazon Bedrock AgentCore**  
- https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html