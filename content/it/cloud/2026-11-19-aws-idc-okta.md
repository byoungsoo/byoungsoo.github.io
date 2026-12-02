---
slug: aws-idc-okta
author: Bys
categories:
- cloud
date: '2026-11-19 01:00:00'
keywords: aws iam identity center okta saml scim oidc kiro
tags:
- iam identity center
- okta
- kiro
title: AWS IAM Identity Center와 Okta 연동 (SAML, SCIM) - Kiro 구독까지
description: "Okta를 AWS IAM Identity Center의 외부 IdP로 연결하고(SAML), SCIM으로 사용자/그룹을 자동 프로비저닝한 뒤 Kiro 구독을 배정하는 과정. AWS IAM Identity Center 없이 Okta를 Kiro에 OIDC로 직접 연결하는 방법도 함께 정리"
draft: false
---

### Okta를 AWS IAM Identity Center의 외부 IdP로 연결하고, Okta 그룹으로 Kiro 구독을 배정하기까지의 과정을 정리한다.  

**결국 내가 알고자하는 핵심은 Okta 에서 모든 계정을 관리하고, AWS IAM Identity Center(IDC) 로 Okta 에서 관리하는 특정 Group, User를 Sync 하는 것이다. 따라서, AWS IAM Identity Center 에는 Sync된 Okta의 Group, User 정보가 보인다. 그리고 Kiro 등에서는 해당하는 AWS IAM IDC 사용자 및 그룹의 구독을 진행하게 된다.**  

- SAML: 로그인(인증)을 Okta가 처리한다.  
- SCIM: Okta의 사용자와 그룹을 AWS IAM Identity Center로 자동 동기화한다.  

전체 흐름은 다음과 같다.  
1. AWS IAM Identity Center 활성화
2. Identity source를 Okta로 변경 (SAML)
3. 자동 프로비저닝 설정 (SCIM)
4. Kiro profile 생성과 구독 배정

5장에서는 AWS IAM Identity Center를 거치지 않고 Okta를 Kiro profile에 OIDC로 직접 연결하는 방법을 따로 정리했다.  

## 1. IAM Identity Center 활성화
AWS 콘솔에서 리전을 고르고 AWS IAM Identity Center 화면에서 `Enable`을 누른다. 리전은 서울을 써도 되고, 뒤에서 만들 Kiro profile의 리전과 달라도 상관없다.  

인스턴스 유형은 두 가지다.  
- **Organization instance**: AWS Organizations가 함께 구성되고, 여러 계정의 identity를 한곳에서 관리한다. [Kiro 문서](https://kiro.dev/docs/enterprise/subscribe/)는 이쪽을 권장한다.  
- **Account instance**: 이 계정에만 적용되는 가벼운 구성이다. 나중에 organization instance로 바꿀 수 없고, 바꾸려면 삭제 후 다시 만들어야 한다.  

테스트 목적이면 account instance로도 시작할 수 있지만, 운영까지 생각한다면 처음부터 organization instance로 만드는 편이 낫다.  

## 2. Identity source를 Okta로 변경 (SAML)
AWS IAM Identity Center와 Okta 콘솔을 오가며 서로의 SAML metadata를 교환한다. 두 콘솔을 모두 열어 두고 진행한다.  

#### 2.1 AWS IAM Identity Center: Service provider metadata 확인
`Settings` → `Identity source` → `Actions` → `Change identity source` → `External identity provider`를 선택한다.  
화면의 **Service provider metadata**에서 아래 값을 복사해 둔다.  
- IAM Identity Center Assertion Consumer Service (ACS) URL
- IAM Identity Center issuer URL

#### 2.2 Okta: 앱 추가와 IdP metadata 다운로드
Okta에 AWS IAM Identity Center를 SAML 앱으로 등록하는 단계다. 2.1에서 받은 ACS URL과 Issuer URL을 넣어 Okta가 인증 결과(SAML assertion)를 어디로 보낼지 알려 주고, 반대로 AWS IAM Identity Center가 Okta를 신뢰할 수 있도록 Okta의 IdP metadata(SSO URL, 서명 인증서)를 받아 둔다.  

1. `Applications` → `Browse App Catalog`에서 **AWS IAM Identity Center**를 검색해 추가한다.  

![okta-app-catalog](/assets/it/cloud/awsidc/okta-app-catalog.png)

2. 앱의 `Sign On` 탭 → `Edit` → `Advanced Sign-on Settings`에 2.1에서 복사한 값을 넣는다.  
   - ACS URL: AWS IAM Identity Center의 ACS URL
   - Issuer URL: AWS IAM Identity Center의 issuer URL
   - Application username format: 사용자마다 고유한 값을 고른다. (예: Okta username)

![okta-sign-on-acs-url](/assets/it/cloud/awsidc/okta-sign-on-acs-url.png)

3. 같은 탭의 `SAML Signing Certificates` → `Actions` → `View IdP Metadata`에서 XML(`<md:EntityDescriptor>` ~ `</md:EntityDescriptor>`)을 복사해 `metadata.xml`로 저장한다.  

![okta-idp-metadata](/assets/it/cloud/awsidc/okta-idp-metadata.png)

#### 2.3 AWS IAM Identity Center: Okta metadata 업로드
AWS IAM Identity Center에 Okta를 신뢰할 IdP로 등록하는 단계다. 2.2에서 받은 Okta metadata를 올리면 AWS IAM Identity Center가 로그인 요청을 Okta로 보내고, Okta가 서명한 SAML assertion을 검증할 수 있게 된다. 이 작업으로 기존 identity source가 Okta로 교체되기 때문에 확정 전에 경고가 나온다.  

2.1 화면으로 돌아와 **Identity provider metadata**에 `metadata.xml`을 업로드한다. 경고 문구를 확인하고 `ACCEPT`를 입력한 뒤 `Change identity source`를 누르면 변경이 확정된다.  

## 3. 자동 프로비저닝 (SCIM)
SAML은 로그인만 처리한다. 사용자가 로그인하려면 AWS IAM Identity Center에 그 사용자가 미리 있어야 하므로, Okta의 사용자와 그룹을 AWS IAM Identity Center로 옮겨 주는 과정이 필요하다. SCIM을 설정하면 Okta에서 사용자를 추가, 변경, 해제할 때마다 AWS IAM Identity Center에 자동으로 반영되어 손으로 사용자를 만들 필요가 없다.  

#### 3.1 AWS IAM Identity Center: SCIM endpoint와 Access token 발급
`Settings` → `Automatic provisioning` → `Enable`을 누르면 SCIM endpoint와 Access token이 나온다.  
- SCIM endpoint 형식: `https://scim.<region>.amazonaws.com/<id>/scim/v2`
- Access token: `Show token`으로 확인한다.  

> 이 값들은 이 화면에서 **한 번만** 보인다. 창을 닫기 전에 반드시 복사해 둔다.  

#### 3.2 Okta: API Integration 설정
Okta가 AWS IAM Identity Center의 SCIM API를 호출할 수 있도록 연결하는 단계다. 3.1에서 받은 SCIM endpoint가 호출 주소, Access token이 인증 수단(Bearer token)이 된다. 연결한 뒤에는 Okta가 어떤 변경을 AWS IAM Identity Center로 보낼지(생성, 속성 변경, 비활성화)를 고른다.  

1. 앱의 `Provisioning` 탭 → `Configure API Integration` (또는 `Integration` → `Edit`)에서 `Enable API integration`을 체크한다.  
2. Base URL에 SCIM endpoint, API Token에 Access token을 넣는다.  
3. `Test API Credentials`로 검증하고 저장한다.  
4. `To App` → `Edit`에서 `Create Users`, `Update User Attributes`를 켠다. 앱 할당을 해제한 사용자를 AWS IAM Identity Center에서도 비활성화하려면 `Deactivate Users`도 켠다.  

![okta-provisioning-to-app](/assets/it/cloud/awsidc/okta-provisioning-to-app.png)

#### 3.3 Okta: 사용자/그룹 할당과 Group Push
1. `Assignments` 탭에서 테스트 사용자나 그룹을 할당한다. 할당된 사용자가 AWS IAM Identity Center로 프로비저닝된다.  
2. `Push Groups` 탭에서 AWS IAM Identity Center로 보낼 그룹(예: `kiro-poc-group`)을 선택하고 저장한다. 상태가 `Active`가 되면 그룹과 멤버가 AWS IAM Identity Center에 반영된 것이다.  

> [AWS 문서](https://docs.aws.amazon.com/singlesignon/latest/userguide/gs-okta.html)에 따르면 같은 Okta 그룹을 Assignments와 Push Groups에 동시에 쓰는 구성은 지원하지 않는다. 그룹 멤버십을 일관되게 유지하려면 Push 전용 그룹을 따로 만드는 것을 권장한다.  

> Okta 사용자는 First name, Last name, Username, Display name 값이 모두 있어야 동기화된다.  

![okta-push-groups](/assets/it/cloud/awsidc/okta-push-groups.png)

#### 3.4 AWS IAM Identity Center: 동기화 확인
AWS IAM Identity Center 콘솔의 `Users`와 `Groups` 화면에 Okta 사용자와 그룹이 보이면 동기화가 된 것이다.  

![idc-groups-synced](/assets/it/cloud/awsidc/idc-groups-synced.png)

## 4. Kiro profile 생성과 구독 배정
1. Kiro 콘솔에서 지원 리전을 고르고 `Sign up for Kiro`를 누른 뒤, IdP로 IAM Identity Center를 선택해 profile을 만든다.  
2. `Users & Groups` → `Add group`에서 구독 티어를 고르고, Okta에서 Push한 그룹(`kiro-poc-group`)을 검색해 `Assign`한다.  
3. 사용자는 Kiro IDE나 CLI에서 AWS IAM Identity Center 로그인을 선택하고 Start URL을 입력한다. 그러면 Okta 로그인 화면으로 넘어가고, Okta 인증을 마치면 Kiro에 로그인된다.  
4. `Billing and Cost Management` → `Charges by service`에서 Kiro 항목으로 비용이 잡히는지 확인한다.  

## 5. (다른 방식) AWS IAM Identity Center 없이 Okta를 Kiro에 직접 연결
Kiro profile은 AWS IAM Identity Center 없이 Okta에 바로 연결할 수도 있다. Kiro 콘솔의 profile 생성 화면에서 `External Identity Provider` → `Okta`를 고르는 방식이다. ([Kiro Okta 연동 문서](https://kiro.dev/docs/enterprise/identity-provider/okta/))  

이 방식에서는 Okta에 앱을 두 개 만든다.  
- **OIDC 앱**: 사용자 로그인을 처리한다. SAML 대신 OIDC를 쓴다.  
- **SCIM 앱**: 사용자와 그룹을 Kiro로 동기화한다. App Catalog의 AWS IAM Identity Center 앱을 쓰지만, 연결 대상은 AWS IAM Identity Center가 아니라 Kiro다.  

> Kiro profile은 계정과 리전 조합마다 하나만 만들 수 있다. 같은 계정에서 AWS IAM Identity Center 방식(1~4장)과 이 방식을 둘 다 테스트하려면 두 profile을 서로 다른 리전에 만들어야 한다.  

#### 5.1 Okta: 로그인용 OIDC 앱 만들기
Kiro 클라이언트(IDE, CLI, Web)가 Okta로 로그인할 때 쓰는 OIDC 앱을 만드는 단계다. Redirect URI는 Okta가 로그인 결과를 돌려줄 Kiro 클라이언트의 주소다.  

1. `Applications` → `Create App Integration`에서 Sign-in method는 `OIDC - OpenID Connect`, Application type은 `Native Application`을 고르고 `Next`를 누른다.  

![okta-oidc-create-app](/assets/it/cloud/awsidc/okta-oidc-create-app.png)

2. 다음 화면은 한 페이지에 모든 항목이 있다. 위에서부터 차례로 채운다.  
   - App integration name: `Kiro-OIDC`를 입력한다.  
   - Client definition: `Use Okta-generated client ID`를 고른다. Okta가 Client ID를 만들고 관리하며, 5.3에서 Kiro 콘솔에 넣을 Client ID가 이 값이다. 다른 옵션인 `Use Client ID Metadata Document (CIMD)`는 클라이언트가 외부 URL에 자기 정보를 담은 문서를 올려 두고 그 URL을 Client ID로 쓰는 방식이다. 주로 MCP 클라이언트처럼 미리 등록하기 어려운 클라이언트에서 쓰고, Kiro 연동에는 쓰지 않는다.  
   - Proof of possession (DPoP): 체크하지 않는다.  
   - Grant type: 기본으로 체크된 `Authorization Code`에 `Refresh Token`을 추가로 체크한다. `Device Authorization`은 체크하지 않는다.  
   - Sign-in redirect URIs: 기본값(`com.okta.<org>:/callback`)을 지우고, `Add URI`로 아래 12개를 하나씩 추가한다.  
     - `kiro://kiro.oauth/callback`
     - `http://localhost:{포트}/oauth/callback`: 포트 3128, 4649, 6588, 8008, 9091, 49153, 50153, 51153, 52153, 53153에 대해 하나씩 (10개)
     - `https://app.kiro.dev/signin/oauth` (Kiro Web용)
   - Sign-out redirect URIs: 기본값(`com.okta.<org>:/`)을 지우고 비워 둔다.  
   - Controlled access: `Limit access to selected groups`를 고르고 `kiro-poc-group`을 선택한다. `Skip group assignment for now`를 고르고 저장한 뒤 `Assignments` 탭에서 `kiro-poc-group`을 할당해도 결과는 같다. [Kiro 문서](https://kiro.dev/docs/enterprise/identity-provider/okta/)는 이 순서로 안내한다.  

![okta-oidc-redirect-uris](/assets/it/cloud/awsidc/okta-oidc-redirect-uris.png)

3. `Save`를 누르고, 앱 상세 화면에 나오는 **Client ID**를 복사해 둔다.  

#### 5.2 Okta: Authorization Server와 scope
Okta가 발급하는 토큰에 Kiro 기능을 쓸 권한(scope)을 담도록 설정하는 단계다. Okta 관리 콘솔의 `Security` → `API` 메뉴에서 진행한다.  
- `codewhisperer:completions`: 인라인 코드 완성
- `codewhisperer:conversations`: 채팅과 대화
- `offline_access`: refresh token 발급. 이 토큰으로 Kiro 세션을 유지한다.  

1. Authorization Server 만들기: `Security` → `API` → `Authorization Servers` 탭에서 `Add Authorization Server`를 누른다. Name은 `Kiro`, Audience는 `kiro`처럼 식별용 값을 넣고 저장한다. Kiro 문서에서 Audience 값을 따로 정하지는 않는다.  
2. Scope 추가: 만든 서버의 `Scopes` 탭 → `Add Scope`에서 `codewhisperer:completions`와 `codewhisperer:conversations`를 추가한다. 둘 다 User consent는 `Implicit`으로 한다.  
3. Access Policy 추가: `Access Policies` 탭 → `Add Policy`에서 아래 항목을 채우고 저장한다.  
   - Name: `Kiro Access Policy`
   - Description: 자유롭게 입력한다. (예: `Allow Kiro-OIDC app to get Kiro scopes`)
   - Assign to: `The following clients:`를 고르고, 아래 입력칸에 `Kiro`를 입력해 `Kiro-OIDC`를 선택한다.  

4. Rule 추가: 정책을 만들면 `Add rule` 버튼이 나온다. Rule은 어떤 조건에서 어떤 scope가 담긴 토큰을 발급할지 정한다. 아래 항목을 채우고 `Create rule`을 누른다.  
   - Rule Name: `Kiro Rule`
   - Grant type: 기본값(`Authorization Code` 체크)을 유지한다.  
   - User is: 기본값(`Any user assigned the app`)을 유지한다.  
   - Scopes requested: `The following scopes:`를 고르고 `codewhisperer:completions`, `codewhisperer:conversations`, `offline_access` 3개를 추가한다.  
   - 나머지 항목(토큰 수명 등): 기본값을 유지한다.  
5. Token Preview로 확인: `Token Preview` 탭에서 OAuth/OIDC client는 `Kiro-OIDC`, Grant type은 `Authorization Code`, Scopes는 위 3개, User는 테스트 사용자로 두고 `Preview Token`을 누른다. Payload의 `scp`에 scope 3개가 모두 나오면 정상이다.  
6. Issuer URI 확인: `Settings` 탭의 Issuer 값을 5.3에서 Kiro 콘솔에 넣는다. Issuer가 `Dynamic (based on request domain)`으로 표시되면, Metadata URI에서 `/.well-known/oauth-authorization-server`를 뺀 값을 쓴다.  
   - Metadata URI: `https://<okta-domain>/.well-known/oauth-authorization-server/oauth2/<server-id>`
   - Issuer URI: `https://<okta-domain>/oauth2/<server-id>`

#### 5.3 Kiro 콘솔: profile 만들기
Kiro profile에 Okta의 Issuer URI와 Client ID를 등록해 Okta를 로그인 IdP로 지정하고, Okta가 사용자를 동기화할 때 쓸 SCIM 토큰을 발급하는 단계다.  

1. `Sign up for Kiro` → `External Identity Provider` → `Okta`를 고른다.  
2. Issuer URI(5.2-6)와 Client ID(5.1-3)를 넣고 `Enable`을 누른다.  
3. `Settings` → `Identity management`에서 **Start URL**과 **SCIM endpoint**를 확인하고, `Access tokens` 탭 → `Generate Token`으로 SCIM 토큰을 발급해 복사해 둔다.  
4. (선택) 사용자가 회사 이메일로 로그인하게 하려면 `Domains` 탭 → `Add domain`에서 회사 도메인(예: `example.com`)을 추가한다. 화면에 나오는 verification token을 DNS(예: Route 53)에 TXT 레코드로 넣어 인증한다. 레코드는 도메인 자체(`example.com`)나 `_kiro-challenge.example.com` 중 한 곳에 넣으면 되고, 24시간 안에 인증해야 한다. 이 단계를 건너뛰면 사용자는 Start URL로 로그인한다.  

![kiro-settings-identity](/assets/it/cloud/awsidc/kiro-settings-identity.png)

#### 5.4 Okta: SCIM 앱 만들기
Okta의 사용자와 그룹을 Kiro로 동기화하는 앱을 만드는 단계다. 3장과 같은 방식이지만, SCIM endpoint와 토큰을 AWS IAM Identity Center가 아니라 Kiro 콘솔에서 받은 값으로 넣는다.  

1. `Browse App Catalog`에서 AWS IAM Identity Center 앱을 하나 더 추가한다. 2장에서 쓴 앱과 다른 새 앱이며, 구분하기 쉽게 이름을 바꿔 두면 좋다. 로그인은 OIDC 앱이 처리하므로 `Sign On` 탭의 SAML 설정은 기본값으로 둔다.  
2. `Provisioning` → `Configure API Integration`에서 `Enable API integration`을 체크하고, Base URL에 Kiro의 SCIM endpoint를, API Token에 Kiro 토큰을 넣는다. `Test API Credentials`로 `verified successfully` 메시지를 확인하고 저장한다.  

![okta-scim-api-integration](/assets/it/cloud/awsidc/okta-scim-api-integration.png)

3. `To App`에서 `Create Users`와 `Update User Attributes`를 켠다.  
4. 그룹을 Push하기 전에 `To App` 아래 Attribute Mappings에서 `department`와 `employeeNumber`를 지운다.  
5. `Assignments` 탭에서 `kiro-poc-group`을 할당한다.  

![okta-scim-assignments](/assets/it/cloud/awsidc/okta-scim-assignments.png)

6. `Push Groups` 탭에서 `kiro-poc-group`을 Push한다. 상태가 `Pushing`에서 `Active`로 바뀌면 Kiro에 반영된 것이다.  

![okta-scim-push-groups](/assets/it/cloud/awsidc/okta-scim-push-groups.png)

> 사용자는 OIDC 앱(로그인)과 SCIM 앱(동기화) 양쪽에 모두 할당되어 있어야 한다. OIDC 앱에 없으면 로그인이 안 되고, SCIM 앱에 없으면 Kiro에 사용자가 생기지 않는다.  

> 여기서는 테스트를 위해 같은 그룹을 Assignments와 Push Groups에 함께 썼다. [Kiro 문서](https://kiro.dev/docs/enterprise/identity-provider/okta/)에 따르면 이렇게 쓰면 그룹에서 사용자를 빼도 Kiro 좌석이 반납되지 않을 수 있으니, 운영에서는 Push 전용 그룹을 따로 만든다.  

#### 5.5 구독 배정과 로그인
1. Kiro 콘솔 `Access management`에서 `Add group`을 누르고, 동기화된 `kiro-poc-group`을 선택해 구독 티어를 배정한다.  

![kiro-assign-group](/assets/it/cloud/awsidc/kiro-assign-group.png)

2. 사용자는 Kiro IDE나 CLI에서 이메일(도메인 인증을 한 경우)이나 Start URL로 로그인한다. 그러면 Okta 로그인 화면으로 넘어가고, Okta 인증을 마치면 Kiro에 로그인된다.  

> Okta 앱에서 사용자 할당을 해제해도 Kiro 구독은 자동으로 회수되지 않는다. 좌석을 반납하려면 Kiro 콘솔에서 해당 사용자의 구독을 직접 삭제해야 한다. 또 이미 로그인된 세션은 다음 토큰 갱신 시점까지 유지된다.  

---

## 📚 References
[1] **Configure SAML and SCIM with Okta and IAM Identity Center**  
- https://docs.aws.amazon.com/singlesignon/latest/userguide/gs-okta.html

[2] **Subscribing your team to Kiro**  
- https://kiro.dev/docs/enterprise/subscribe/

[3] **Okta - Connecting your identity provider (Kiro)**  
- https://kiro.dev/docs/enterprise/identity-provider/okta/
