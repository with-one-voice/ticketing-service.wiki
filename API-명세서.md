<aside>
💡

- 모든 요청에는 Header에 jwt를 포함
    - application/json : Bearer {access_token}

(회원가입, 로그인은 제외)

- 로그인 요청의 response header에는 토큰을 포함
    - application/json : Bearer {access_token}
</aside>