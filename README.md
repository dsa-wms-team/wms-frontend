# wms-frontend

물류센터(DC) 재고관리 시스템의 프론트엔드 저장소입니다.
위치별 재고 검색, 입고·출고·이동, 재고실사, 이력 취소를 웹과 휴대폰에서 처리합니다.

- 백엔드 저장소: [dsa-wms-team/wms-backend](https://github.com/dsa-wms-team/wms-backend)
- 기간: 2026-12-21 ~ 2027-02-09 (1차 마감 1/23, 2차 마감 2/9)
- 팀: 강수민, 정지훈, 최정민, 최현서

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 언어 | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| 화면 | ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white) |
| 스타일 | ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![clsx](https://img.shields.io/badge/clsx-555555?style=flat-square) ![tailwind-merge](https://img.shields.io/badge/tailwind--merge-0891B2?style=flat-square) |
| 서버 데이터 | ![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white) |
| 화면 상태 | ![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square) |
| API 호출 | ![fetch](https://img.shields.io/badge/fetch_공통_함수-374151?style=flat-square) |
| 폼·검사 | ![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=flat-square&logo=reacthookform&logoColor=white) ![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white) |
| 날짜 | ![date-fns](https://img.shields.io/badge/date--fns-770C56?style=flat-square) |
| 목 데이터 | ![MSW](https://img.shields.io/badge/MSW-FF6A33?style=flat-square&logo=mockserviceworker&logoColor=white) |
| 오류 처리 | ![react-error-boundary](https://img.shields.io/badge/react--error--boundary-20232A?style=flat-square&logo=react&logoColor=61DAFB) |
| 코드 품질 | ![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white) ![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=flat-square&logo=prettier&logoColor=black) |
| 커밋 전 검사 | ![Husky](https://img.shields.io/badge/Husky-42B983?style=flat-square) ![lint-staged](https://img.shields.io/badge/lint--staged-6B7280?style=flat-square) |
| 테스트 (선택) | ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) |
| 배포 | ![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=black) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) |

- 스타일: `cn()` 함수로 clsx와 tailwind-merge를 함께 씁니다.
- API 호출: `src/lib/api.js` 공통 함수만 씁니다.
- 코드 품질: Prettier에 prettier-plugin-tailwindcss, ESLint에 eslint-config-prettier를 함께 씁니다.
- 배포: EC2의 Nginx가 빌드 결과(정적 파일)를 서빙하고 `/api`는 백엔드로 프록시합니다.
