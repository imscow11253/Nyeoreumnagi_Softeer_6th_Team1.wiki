# 🌱 Refresh Token을 UUID로 할까 JWT로 할까?

## 📌 상황

사용자 인증/인가를 위해서 JWT 로직을 구현하기로 했다. 

근데 refresh token 을 jwt로 할지 uuid로 할지 논의가 생겼다. 

---

## 📌 논의 

- JWT를 사용하는 경우
    - Refresh Token에 ‎`userId`를 담을 수 있음.
    - 유효기간을 설정할 수 있음.
    - Refresh Token에서 꺼낸 ‎`memberId`로 DB 인덱스 조회가 가능함.

- UUID를 사용하는 경우
    - 토큰에 아무 정보도 담지 않음.
    - 유효기간이 긴 JWT에 사용자 정보를 담는 것이 불안하다는 의견이 있음.
    - UUID로 회원을 찾으려면 풀서치가 필요함. (UUID 컬럼에 인덱스 추가 필요) --> 리소스가 추가로 필요함.

- 추가 논의
    - JWT의 본래 목적은 DB를 조회하지 않고 토큰에서 정보를 추출하는 것.
    - DB에 저장한다면 JWT의 의미가 퇴색됨.

---

## 📌 결론

- JWT 토큰을 DB에 저장하는 것은 적합하지 않음.
- UUID를 Refresh Token으로 사용하고, Redis에서 유효기간을 관리하는 방식이 더 적합하다고 판단함.
- 우리 팀은 UUID 기반 Refresh Token과 Redis를 통한 유효기간 관리로 결정함.