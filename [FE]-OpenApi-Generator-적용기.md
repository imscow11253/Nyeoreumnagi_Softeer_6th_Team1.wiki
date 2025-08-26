# 1. 구현 과정

### 1. **openapi-generator-cli 설치하기**

```bash
pnpm install @openapitools/openapi-generator-cli -g

openapi-generator-cli version # openapitools.json 생성
```

### 2. **openapi-generator-cli 기본 세팅**
package.json
```json
{
	"script": {
		,,,
		"generate" : "./generate_openapi_types.sh",
		,,,
	}
}
```
openapitools.json
(`openapi-generator-cli version` 실행하면 자동으로 생성된다)
```json
// openapitools.json(typescript-fetch version)
{
  "$schema": "./node_modules/@openapitools/openapi-generator-cli/config.schema.json",
  "spaces": 2,
  "generator-cli": {
    "version": "7.10.0"
  }
}
```
generate_openapi_types.sh
```bash
#!/bin/sh

EXIT_SUCCESS=0
EXIT_OPENAPI_GENERATE_FAIL=70

openapi-generator-cli generate -i "${VITE_API_URL}api-docs" -g typescript-fetch -o ./src/types/openapiGenerator --skip-validate-spec
if [ $? -ne 0 ]; then
  echo 'OpenAPI 타입 생성에 실패했습니다.'
  exit $EXIT_OPENAPI_GENERATE_FAIL
fi

echo 'OpenAPI 타입 생성에 성공했습니다.'
exit $EXIT_SUCCESS
```

### 3. 타입 생성

아래 명렁어를 실행하면 `src/types/openapiGenerator` 폴더에 자동으로 생성된다.

```bash
pnpm generate
```

# 2. 트러블슈팅

### 1. 자바 호환성 문제

[문제]

OpenAPI Generator가 Java 11 이상을 요구하는데, 현재 시스템에 설치된 Java 버전이 8 또는 그 이하여서 발생

- 에러
    
    Error: Exception in thread "main" java.lang.UnsupportedClassVersionError: org/openapitools/codegen/OpenAPIGenerator has been compiled by a more recent version of the Java Runtime (class file version 55.0), this version of the Java Runtime only recognizes class file versions up to 52.0
    

[해결]

Java 11 이상 설치

https://sober-developer.tistory.com/19

### 2. `.env` 파일에서 변수를 읽지 못함

[문제]

셸 스크립트는 기본적으로 .env 파일을 자동으로 읽지 않음

```bash
[error] The spec file is not found: /v3/api-docs
[error] Check the path of the OpenAPI spec and try again.
```

[해결]

```bash
# .env 파일에서 환경변수 로드
if [ -f .env ]; then
  export $(cat .env | grep -v '^#' | xargs)
fi
```