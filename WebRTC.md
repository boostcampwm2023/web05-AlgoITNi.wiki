[[WebRTC connectivity - Web APIs | MDN]](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Connectivity)

[[Signaling and video calling - Web API | MDN]](https://developer.mozilla.org/ko/docs/Web/API/WebRTC_API/Signaling_and_video_calling)

# Signal

WebRTC는 중간에 일종의 서버 없이는 연결을 만들 수 없다 → signal channel / signaling service

`Offer`와 `Answer`를 위해 교환해야 하는 정보는 SDP

단, 시그널링 서버는 시그널링 데이터에 대해 몰라도 됨

비록 SDP이지만 몰라도 큰 문제가 없으며 그저 시그널링 서버를 통해 상대편으로 가기만 하면 됨

1. A Offer 생성 → B에게 선택한 signal channel을 이용해 Offer를 보냄
2. B가 signal channel을 이용해 Offer를 수신 → Answer를 생성
3. A에게 signal channel을 이용해 Answer를 전달

## SDP

[[SDP - MDN Web Docs 용어 사전: 웹 용어 정의 | MDN]](https://developer.mozilla.org/ko/docs/Glossary/SDP)

세션 기술 프로토콜

P2P 연결을 설명하는 표준

오디오 및 비디오의 코덱, 소스 주소, 타이밍 정보가 포함

```
v=0
o=alice 2890844526 2890844526 IN IP4 host.anywhere.com
s=
c=IN IP4 host.anywhere.com
t=0 0
m=audio 49170 RTP/AVP 0 
a=rtpmap:0 PCMU/8000
m=video 51372 RTP/AVP 31
a=rtpmap:31 H261/90000
m=video 53000 RTP/AVP 32
a=rtpmap:32 MPV/90000
```

단독으로 사용되지 않으며 RTP, RTSP와 같은 프로토콜에 의해 사용


SDP는 세션을 설명하는 방법으로 WebRTC의 구성요소이기도 하다


# Session description

WebRTC연결에서 엔드포인트의 구성을 session description이라 부름

desription은 전송되는 미디어의 종류, 형식, 사용중인 프로토콜 등이 포함

해당 정보는 SDP를 사용하여 교환 및 저장

사용자가 다른 사용자에게 WebRTC 호출을 시작하면 특별한 description이 생성 → `Offer`

이 description에는 송신자에 대한 모든 정보가 포함

수신자는 `Answer`로 응답 → 상대방에 관한 description

위와 같은 방법으로 두 장치는 미디어 데이터 교환을 위해 필요한 정보를 서로 공유

이러한 교환은 ICE를 사용하며 다룰 수 있으며 ICE는 두 기기가 분리된 NAT에 존재하더라도 `Offer`과 `Answer`를 교환할 수 있는 중재자 역할을 수행

이어서 각 피어는 두 가지 description을 보관

- 자신을 설명하는 local description
- 다른 피어를 설명하는 remote description

`Offer`/`Answer` 프로세스는 통신의 처음 뿐만 아니라 통신의 형식 등의 설정이 바뀔 필요가 있을 때 수행

새로운 통신인지 기존 통신인지 여부에 관계없이 기본적으로 수행해야 하는 단계는 아래와 같음 (단, ICE는 제외)
(송신자: A, 수신자: B)

1. A가 [MediaDevices.getUserMedia](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)를 통해 로컬 미디어 캡처
2. A가 [RTCPeerConnection.addTrack()](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/addTrack)을 통해 요청을 생성
3. A가 [RTCPeerConnection.createOffer()](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createOffer)를 호출하여 `Offer`를 생성
4. A가 [RTCPeerConnection.setLocalDescription()](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/setLocalDescription)를 호출하여 `Offer`를 local description으로 설정
5. A가 STUN 서버에게 ICE candidates를 생성하도록 요청
6. A가 시그널링 서버를 이용해 `Offer`를 수신자에게 전달
7. B는 `Offer`를 수신한 후 [RTCPeerConnection.setRemoteDescription()](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/setRemoteDescription)를 호출하여 remote description으로 설정
8. B는 A를 위해 필요한 설정을 수행 (로컬 미디어 캡처, [RTCPeerConnection.addTrack()](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/addTrack)를 이용해 각 미디어 트랙을 피어 연결에 연결)
9. B는 [RTCPeerConnection.createAnswer()](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createAnswer)를 호출하여 `Answer`를 생성
10. B는 [RTCPeerConnection.setLocalDescription()](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/setLocalDescription)를 호출하여 `Answer`를 전달하며 자신의 local description으로 설정
11. B는 시그널링 서버를 이용해 `Answer`를 A에게 전달
12. A는 [RTCPeerConnection.setRemoteDescription()](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/setRemoteDescription)를 이용해 `Answer`를 remote description으로 설정
13. A와 B는 서로 자신의 피어에 대한 정보를 알고 있으며 미디어가 의도한 대로 흘러가기 시작

![image](https://github.com/boostcampwm2023/web05-AlgoITNi/assets/96584994/224afba9-512d-49e6-bcac-9a550de3799b)

## ICE

[[ICE - MDN Web Docs 용어 사전: 웹 용어 정의 | MDN]](https://developer.mozilla.org/ko/docs/Glossary/ICE)

대화형 연결 구축

네트워크 토폴로지에 관계없이 두 피어를 연결하기 위해 WebRTC에서 사용하는 프레임워크

이 프로토콜을 사용하면 두 피어가 모두 NAT를 사용하여 해당 로컬 네트워크의 다른 장치와 글로벌 IP를 공유하는 경우에도 서로 연결을 찾고 설정할 수 있다

두 피어를 연결하기 위해 지연 시간이 가장 짧은 경로를 찾고 아래 옵션을 순차적으로 실행

1. 직접 UDP 연결 (이 경우에만 STUN 서버는 피어의 네트워크 연결 주소를 찾는데 사용)
2. HTTP 포트를 통한 직접 TCP 연결
3. HTTPS 포트를 통한 직접 TCP 연결
4. relay/TURN 서버를 통한 간접 연결 (직접 연결이 실패한 경우)

### NAT

네트워크 주소 변환 (Network Address Translation)

여러 대의 컴퓨터가 IP 주소를 공유하도록 하는 기술

로컬 네트워크 각 컴퓨터에 고유한 주소를 할당하고 들어오고 나가는 네트워크 트래픽을 조정하여 데이터를 올바른 위치로 보냄

### STUN

NAT용 세션 탐색 유틸리티 (Sesstion Traversal Utilities for NAT)

NAT 주변에서 데이터를 전송하기 위한 보조 프로토콜

IP 주소, 포트 및 NAT 뒤의 네트워크 컴퓨터의 연결 상태를 반환

### TURN

Traversal Usin Relays around NAT

컴퓨터가 NAT 또는 방화벽 뒤에서 데이터를 주고받을 수 있도록 하는 프로토콜

WebRTC에서 임의의 두 장치가 P2P 연결을 시작할 수 있도록 하는 데 사용

## ICE Candidate

피어는 미디어에 대한 정보를 교환할 뿐만 아니라 네트워크 연결에 대한 정보도 교환해야 함

이를 ICE Candidate라 하며 피어가 직접 또는 TURN 서버를 통해 통신할 수 있는 방법을 설명

이상적인 후보는 UDP지만 TCP도 허용

단, TCP는 UDP를 사용할 수 없거나 미디어 스트리밍에 적합하지 않은 방식으로 제한되는 경우에만 사용

또한, 모든 브라우저가 TCP를 통한 ICE를 지원하는 것도 아님

# 예제 코드

[미디어 기기 시작하기  |  WebRTC](https://webrtc.org/getting-started/media-devices?hl=ko)

[Real time communication with WebRTC  |  Google Codelabs](https://codelabs.developers.google.com/codelabs/webrtc-web#0)
