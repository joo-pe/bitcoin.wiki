Welcome to the bitcoin wiki!

아래 파악 필요.

https://bitcoinj.org/getting-started-java

## 1. bitcoingj 기본구조

NetworkParameters : 현재 네트워크 (프로덕션 또는 테스트)를 선택 하는 인스턴스입니다.
Wallet :  저장할 수 ECKey의 및 기타 데이터를.
PeerGroup : 네트워크 연결을 관리 하는 인스턴스입니다.
BlockChain : 비트 코인을 작동시키는 공유 글로벌 데이터 구조를 관리 하는 인스턴스.
BlockStore : 디스크와 같은 어딘가에 블록 체인 데이터 구조를 유지 하는 인스턴스.
WalletEventListener : 지갑 이벤트를 수신하는 구현.

