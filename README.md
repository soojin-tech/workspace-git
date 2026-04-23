# 💌 Love Letter App

> FastAPI + MySQL + Docker로 만든 온라인 러브레터 웹 애플리케이션  
> 편지를 작성해 DB에 저장하고, 이름과 이메일로 편지를 열어볼 수 있습니다.

---

## 🔗 Repository

[https://github.com/soojin-tech/workspace-git](https://github.com/soojin-tech/workspace-git)

---

## 🛠 Tech Stack

| 분류 | 기술 |
|------|------|
| 백엔드 | FastAPI, Uvicorn |
| DB | MySQL (PyMySQL, Pandas read_sql) |
| 템플릿 | Jinja2 |
| 프론트엔드 | Tailwind CSS (CDN), Vanilla JS |
| 배포 | Docker |

---

## ✨ 주요 기능

### 1. 러브레터 작성 (`/form`)
- 보내는 분 이메일, 받는 분 이름 입력
- 메시지 최대 3줄 작성
- 폼 제출 시 MySQL DB에 INSERT 저장

### 2. 러브레터 열어보기 (`/`)
- 이름 + 이메일 입력으로 본인에게 온 편지 조회
- 카드 열리는 플립 애니메이션 효과
- 타이핑 효과로 메시지 출력
- 벚꽃 배경음악 자동 재생 (클릭 시 시작)

---

## 📁 프로젝트 구조

```
workspace-git/
└── letter/
    ├── app.py                  # FastAPI 메인 앱 (라우팅 + DB 연결)
    ├── requirements.txt        # 의존성 목록
    ├── Dockerfile              # Docker 빌드 설정
    ├── static/
    │   ├── audio/              # 배경음악 (Sakura Romance)
    │   ├── css/                # 커스텀 CSS (style.css, result.css)
    │   ├── fonts/              # 한국어 폰트 (BlackHanSans)
    │   ├── img/                # 배경 이미지 (webp)
    │   └── js/                 # 카드 애니메이션 JS
    └── templates/
        ├── base.html           # 공통 레이아웃
        ├── index.html          # 편지 열어보기 메인 화면
        ├── letterForm.html     # 편지 작성 폼
        └── letter_result.html  # 편지 결과 화면 (카드 애니메이션)
```

---

## 🗄️ DB 스키마

```sql
CREATE TABLE cards (
    id      INT AUTO_INCREMENT PRIMARY KEY,
    email   VARCHAR(255),
    nm      VARCHAR(100),
    message1 TEXT,
    message2 TEXT,
    message3 TEXT
);
```

---

## 🚀 실행 방법

### 로컬 실행

```bash
cd letter
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

> `app.py` 내 `db_config`의 host / user / password / database를 본인 MySQL 설정에 맞게 수정하세요.

### Docker 실행

```bash
# 이미지 빌드 (프로젝트 루트에서 실행)
docker build -t love-letter-app .

# 컨테이너 실행
docker run -p 8000:8000 love-letter-app
```

브라우저에서 `http://localhost:8000` 접속

---

## 📦 사용 라이브러리

```
fastapi, uvicorn, jinja2, pymysql, pandas, python-multipart
```
