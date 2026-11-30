<img src="assets/banner.svg" width="100%" alt="Farhan Dada, building on the side">

<p align="center">
<img src="https://img.shields.io/badge/Next.js-111111?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/TypeScript-111111?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/React-111111?style=for-the-badge&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/PostgreSQL-111111?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Prisma-111111?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma"> <img src="https://img.shields.io/badge/Tailwind-111111?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind"> <img src="https://img.shields.io/badge/Docker-111111?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/Google_Cloud-111111?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud"> <img src="https://img.shields.io/badge/GitHub_Actions-111111?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"> <img src="https://img.shields.io/badge/Python-111111?style=for-the-badge&logo=python&logoColor=white" alt="Python">
</p>

<br>

<table>
<tr>
<td width="34%" valign="top">
<a href="https://github.com/farhandada/quran-app"><img src="assets/layl-readalong.png" width="100%" alt="Layl read-along view"></a>
</td>
<td valign="top">

### [Layl](https://github.com/farhandada/quran-app)

A Next.js 16 PWA for streaming Quran recitations, with ayah-by-ayah read-along.

- **Passage detection:** parses the surah and ayah range from the source title, then verifies them against the audio with whisper.cpp. Anything that isn't recitation gets filtered out.
- **Forced alignment:** every ayah gets a timestamp, so the text tracks the audio in real time.
- **Self-hosted on a GCE e2-micro** with Docker Compose and Caddy. Audio is served from R2. A conditional `UPDATE` in Postgres enforces the storage quota under concurrent uploads, and a Cloud Function cuts billing if the month goes over budget.

<sub>Next.js · TypeScript · PostgreSQL · Prisma · whisper.cpp · ffmpeg · Docker · GitHub Actions</sub>

</td>
</tr>
</table>

<p align="center"><sub><b>Next up:</b> a potluck and event planner for my masjid</sub></p>

<p align="center">
<a href="https://www.linkedin.com/in/farhandada/"><img src="https://img.shields.io/badge/LinkedIn-111111?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>
