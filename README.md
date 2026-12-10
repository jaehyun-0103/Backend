# 🤴 We in 전

![header](https://capsule-render.vercel.app/api?type=waving&height=200&color=gradient&customColorList=28&text=We%20in%20전&textBg=false&animation=twinkling&reversal=true&fontAlign=50&desc=위인전에%20들어가다&descSize=20&descAlignY=19)
<br/>

# 📢 Introduction

### We in 전은 AI를 활용한 과거 인물과 현재를 잇는 역사 학습 서비스입니다.

### 과거 인물들이 어떤 가치관, 생각을 가지고 있는지 궁금하신가요?

### 직접 대화해 알아보세요! 여러분은 재밌게 역사 지식을 습득할 수 있습니다!

[Medium](https://medium.com/@louisgood0625/63019f934da4)

> **📌 저장소 안내 (Fork)**
> 팀 원본 저장소(`2024-Summer-Bootcamp-team-C/Backend`)에서 포크한 백엔드 저장소입니다. (개발 기간: `2024.06.25 ~ 2024.08.02`, 7인 팀)
>
> **본인 담당 영역 (`조재현`·백엔드 팀장 / Backend·DevOps)**
> - 초기 Django 프로젝트·데이터 모델 세팅 및 상위 `Docker` 저장소(Git Submodule 통합 Compose) 구성
> - 사용자·인물별 퍼즐 진행도(`puzzle_cnt`) 기반 퀴즈 API 구현 및 Swagger(`drf-yasg`) 명세 작성
> - `APScheduler`(1,000초 주기) 기반 대시보드 통계 사전 집계·Redis JSON 캐싱 및 초기 1회 캐시 선적재
> - 대화창 진입 시 Redis `INCR` 접속 수 누적 및 주기적 DB 일괄 동기화 배치 구현
> - AWS S3 미디어 URL 직렬화 및 `django-prometheus`·Prometheus·Grafana(프로비저닝)·cAdvisor·Node Exporter 모니터링 연동

<br/>

# 📖 DEMO

### 로그인
  <img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/gif/login.gif" >

  <br/>
  
### 선택
<table>
  <tr>
    <td>
      <p>나라</p>
      <img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/gif/country.gif" alt="나라별">
    </td>
    <td>
      <p>분야</p>
      <img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/gif/field.gif" alt="분야별">
    </td>
    <td>
      <p>전체</p>
      <img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/gif/all.gif" alt="전체">
    </td>
  </tr>
</table>

<br/>

### 인물 선택 시
  <img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/gif/select.gif" alt="전체">
  
  <br/>
  
### 더 알아보기
  <img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/gif/video.gif" alt="전체">
  
  <br/>

### 채팅
  <img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/gif/chat.gif" alt="전체">
  
  <br/>

### 퀴즈
  <img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/gif/quiz.gif" alt="전체">
  
  <br/>
  
### 차트
  <img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/gif/chart.gif" alt="전체">

  <br/>
  <br/>

# ⚙ System Architecture

<img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/image/systemArchitecture.png?raw=true" >

<br/>

# 🛠 Tech Stack

<table width="1000">
<tr align="center">
  <th width="200">Frontend</th>
  <th width="200">Backend</th>
  <th width="200">Monitoring</th>
  <th width="200">DevOps</th>
  <th width="200">Etc..</th>
</tr>
<tr>
  <td align="center">
    <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=React&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/tailwindcss-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"/></br>
  </td>
  <td align="center">
    <img src="https://img.shields.io/badge/python-3776AB?style=for-the-badge&logo=python&logoColor=white"/></br> 
    <img src="https://img.shields.io/badge/django-092E20?style=for-the-badge&logo=django&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/djangochannels-010101?style=for-the-badge&logo=django&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/celery-37814A?style=for-the-badge&logo=celery&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/rabbitmq-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/redis-FF4438?style=for-the-badge&logo=redis&logoColor=white"/></br>     <img src="https://img.shields.io/badge/MySql-4479A1?style=for-the-badge&logo=MySql&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/AMAZON_RDS-527FFF?style=for-the-badge&logo=AMAZONRDS&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/AMAZON_S3-569A31?style=for-the-badge&logo=AMAZONS3&logoColor=white"/></br>
  </td>
  <td align="center">
    <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=Grafana&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/Cadvisor-34E0A1?style=for-the-badge&logo=tripadvisor&logoColor=white"/>
</br>
    <img src="https://img.shields.io/badge/Node Exporter-5FA04E?style=for-the-badge&logoColor=white"/>
</br>

  </td>
  <td align="center">
       <img src="https://img.shields.io/badge/AMAZON_EC2-FF9900?style=for-the-badge&logo=AMAZONEC2&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=Docker&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/githubactions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=NGINX&logoColor=white"/></br>
  </td>
  <td align="center">
    <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=Swagger&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=Notion&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=Slack&logoColor=white"/></br>
    <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=Figma&logoColor=white"/></br>
 <img src="https://img.shields.io/badge/postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white"/></br>

  </td>
</tr>
</table>

<br/>

# 💾 ERD

<img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/image/erd.png?raw=true" >
<br/>

# 📜 Swagger

<img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/image/swagger.png?raw=true" >
<br/>

# 🖥 Monitoring

### Grafana & Prometheus

<img src = "https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/image/monitoring.png" width=90%>

<br/>

# 🧐 How to start

### Clone Repository

```
git clone --recursive https://github.com/2024-Summer-Bootcamp-team-C/Docker
```

### Set up secrets.json in Backend folder

```
# secrets.json
{
    "SECRET_KEY": "",
    "DATABASES": {
        "default": {
            "ENGINE": "",
            "NAME": "",
            "USER": "",
            "PASSWORD": "",
            "HOST": "",
            "PORT": ""
        }
    },

    # ElevenLabs
    "ELEVENLABS_API_KEY": "",
    "ELEVENLABS_VOICE_ID": "",
    "ELEVENLABS_MODEL_ID": "",

    # Naver Clova
    "NAVER_CLIENT_ID": "",
    "NAVER_CLIENT_SECRET": "",

    # AWS
    "AWS_ACCESS_KEY_ID": "",
    "AWS_SECRET_ACCESS_KEY": "",
    "AWS_BUCKET_NAME": "",
    "AWS_S3_REGION_NAME": "",

    # OpenAI
    "OPENAI_API_KEY": ""
}
```

### Run Docker

```
docker-compose build
docker-compose up
```

<br/>

# ✨ Team Member

<table width="1000">
<thead>
</thead>
<tbody>
<tr>
<th>Pictures</th>
<td width="100" align="center">
<a href="https://github.com/kingjinyong">
<img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/people/jinyoung.jpeg?raw=true" width="60" height="60">
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/choihooo">
<img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/people/choiho.jpeg" width="60" height="60">
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/D0nghyeonLee">
<img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/people/donghyun.jpg?raw=true" width="60" height="60">
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/yena0213">
<img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/people/yena.jpeg?raw=true" width="60" height="60">
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/jaehyun-0103">
<img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/people/jaehyun.jpeg?raw=true" width="60" height="60">
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/pgc0419">
<img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/people/geunchae.jpeg?raw=true" width="60" height="60">
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/yunseo0000">
<img src="https://raw.githubusercontent.com/jaehyun-0103/Backend/develop/.github/ISSUE_TEMPLATE/assets/people/yunseo.png?raw=true" width="60" height="60">
</a>
</td>


</tr>
<tr>
<th>Name</th>
<td width="100" align="center">김진용</td>
<td width="100" align="center">최 호</td>
<td width="100" align="center">이동현</td>
<td width="100" align="center">이예나</td>
<td width="100" align="center">조재현</td>
<td width="100" align="center">박근채</td>
<td width="100" align="center">이윤서</td>
</tr>
<tr>
<th>Position</th>
<td width="150" align="center">
Frontend<br>
Leader<br>
</td>
<td width="150" align="center">
Frontend<br>
</td>
<td width="150" align="center">
Frontend<br>
</td>
<td width="150" align="center">
Frontend<br>
</td>
<td width="150" align="center">
Backend<br>
DevOps<br>
</td>
<td width="150" align="center">
Backend<br>
DevOps<br>
</td>
<td width="150" align="center">
Backend<br>
DevOps<br>
</td>
</tr>
<tr>
<th>GitHub</th>
<td width="100" align="center">
<a href="https://github.com/kingjinyong">
<img src="https://img.shields.io/badge/kingjinyong-white?style=for-the-badge&logo=github&logoColor=black"/></br>
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/choihooo">
<img src="https://img.shields.io/badge/choihooo-white?style=for-the-badge&logo=github&logoColor=black"/></br>
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/D0nghyeonLee">
<img src="https://img.shields.io/badge/D0nghyeonLee-white?style=for-the-badge&logo=github&logoColor=black"/></br>
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/yena0213">
<img src="https://img.shields.io/badge/yena0213-white?style=for-the-badge&logo=github&logoColor=black"/></br>
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/jaehyun-0103">
<img src="https://img.shields.io/badge/jaehyun--0103-white?style=for-the-badge&logo=github&logoColor=black"/></br>
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/pgc0419">
<img src="https://img.shields.io/badge/pgc0419-white?style=for-the-badge&logo=github&logoColor=black"/></br>
</a>
</td>
<td width="100" align="center">
<a href="https://github.com/yunseo0000">
<img src="https://img.shields.io/badge/yunseo0000-white?style=for-the-badge&logo=github&logoColor=black"/></br>
</a>
</td>

</tr>
</tbody>
</table>
