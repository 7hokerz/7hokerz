## Hi there 👋

## Tech Stack

[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/) [![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot) [![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/) [![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/) [![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/) [![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/) [![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white)](https://firebase.google.com/)


## Ongoing Project

### QuizGen — AI 기반 학습 문제 자동 생성 서비스

사용자가 제공한 자료를 바탕으로 AI가 학습 문제를 생성하는 서비스 | 2026.12 기준 누적 가입자 수 **500+**

**Tech Stack**
- Backend: TypeScript, NestJS
- Frontend: Next.js
- Database: PostgreSQL, Firestore
- Infrastructure: Google Cloud Run, Cloud Tasks, Cloud Storage, Firebase App Hosting, Cloudflare
- DevOps: Terraform, Docker, GitHub Actions

**주요 구현**
- **AI 퀴즈 생성**: 퀴즈 생성 프롬프트 설계, LLM 출력의 근거 인용, 형식 검증, 정답 계산 로직 구현
- **오디오 & 영상 전사**: 브라우저에서 FFmpeg.wasm 기반 오디오 추출 & 분할, Cloud Tasks와 별도 전사 워커에서 FFmpeg, OpenAI STT 처리
- **결제 & 환불**: KG이니시스 연동, 멱등성 기반 중복 결제 방지, 승인 후 처리 실패 시 비동기 망취소 보상
- **인프라 & 배포**: Terraform으로 staging/production 환경 관리, GitHub Actions의 WIF 기반 키리스 배포와 최소 권한 IAM 적용

#### Site

- [QuizGen.kr - AI quiz generation platform](https://quizgen.kr)


## 🏆 Contribution

<p>
  <a href="https://github.com/firebase/firebase-tools"><img src="https://avatars.githubusercontent.com/u/1335026?s=48&v=4" alt="Firebase" width="32" height="32" /></a>
  <a href="https://github.com/genkit-ai/genkit"><img src="https://avatars.githubusercontent.com/u/166032008?s=48&v=4" alt="Genkit" width="32" height="32" /></a>
  <a href="https://github.com/google-gemini/gemini-cli"><img src="https://avatars.githubusercontent.com/u/161781182?s=48&v=4" alt="Google Gemini" width="32" height="32" /></a>
  <a href="https://github.com/googleapis/nodejs-storage"><img src="https://avatars.githubusercontent.com/u/16785467?s=48&v=4" alt="Google APIs" width="32" height="32" /></a>
  <a href="https://github.com/nodejs/undici"><img src="https://avatars.githubusercontent.com/u/9950313?s=48&v=4" alt="Node.js" width="32" height="32" /></a>
  <a href="https://github.com/DefinitelyTyped/DefinitelyTyped"><img src="https://avatars.githubusercontent.com/u/3637556?s=48&v=4" alt="DefinitelyTyped" width="32" height="32" /></a>
</p>

| Repository | PR | Summary |
| --- | --- | --- |
| `firebase/firebase-tools` | [#10490](https://github.com/firebase/firebase-tools/pull/10490) | Supported `generateSignedPostPolicyV4` endpoint in storage emulator |
| `firebase/firebase-tools` | [#10669](https://github.com/firebase/firebase-tools/pull/10669) | Added the `apphosting:secrets:revokeaccess` command |
| `genkit-ai/genkit` | [#4209](https://github.com/genkit-ai/genkit/pull/4209) | Preserved legacy image URL handling when `contentType` is missing |
| `google-gemini/gemini-cli` | [#21123](https://github.com/google-gemini/gemini-cli/pull/21123) | Prevented unhandled `AbortError` crashes during stream loop detection |
| `googleapis/nodejs-storage` | [#2716](https://github.com/googleapis/nodejs-storage/pull/2716) | Fixed V4 policy URL generation in emulator mode |
| `nodejs/undici` | [#5009](https://github.com/nodejs/undici/pull/5009) | Updated JSDoc to reflect the `allowH2` default value |
| `DefinitelyTyped/DefinitelyTyped` | [#74884](https://github.com/DefinitelyTyped/DefinitelyTyped/pull/74884) | Replaced `NodeJS.ReadableStream` with `stream.Readable` in `@types/pdfkit` |

<details>
<summary> Full Contribution List </summary>

| Repository | PR | Summary |
| --- | --- | --- |
| `genkit-ai/genkit` | [#4263](https://github.com/genkit-ai/genkit/pull/4263) | Fixed type overload shadowing for OpenAI models with specific suffixes |
| `genkit-ai/genkit` | [#4280](https://github.com/genkit-ai/genkit/pull/4280) | Generalized STT module naming and added `gpt-4o-mini-transcribe` |
| `genkit-ai/genkit` | [#4330](https://github.com/genkit-ai/genkit/pull/4330) | Added test coverage for the audio module |
| `genkit-ai/genkit` | [#4497](https://github.com/genkit-ai/genkit/pull/4497) | Fixed Google AI provider and model configuration in test apps |
| `genkit-ai/genkit` | [#4708](https://github.com/genkit-ai/genkit/pull/4708) | Fixed invalid model ID errors in transcription models |
| `genkit-ai/genkit` | [#4786](https://github.com/genkit-ai/genkit/pull/4786) | Added translation adapter and translation flow in test apps |
| `genkit-ai/genkit` | [#5036](https://github.com/genkit-ai/genkit/pull/5036) | Explicitly allowed `null` types in `promptDir` |
| `genkit-ai/genkit` | [#5201](https://github.com/genkit-ai/genkit/pull/5201) | Fixed `ValidationResponse` typing and cached AJV validators |
| `genkit-ai/genkit` | [#5389](https://github.com/genkit-ai/genkit/pull/5389) | Added `gpt-5.x` supported models |
| `genkit-ai/genkit` | [#5886](https://github.com/genkit-ai/genkit/pull/5886) | Added strict structured outputs support |
| `genkit-ai/genkit` | [#6357](https://github.com/genkit-ai/genkit/pull/6357) | Added `gpt-5.6` supported models |

</details>

<!--
[![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2F7hokerz&count_bg=%2379C83D&title_bg=%23555555&icon=&icon_color=%23E7E7E7&title=hits&edge_flat=false)](https://hits.seeyoufarm.com)
**7hokerz/7hokerz** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
