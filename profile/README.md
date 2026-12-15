<h1 align="center">컨테이너 환경의 침해사고 분석을 위한<br>메모리 포렌식 기반 실행 문맥 재구성</h1>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/kkudrok-logo-dark.png">
    <img src="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/kkudrok-logo.png" alt="KKudroK" width="520">
  </picture>
</p>

<p align="center">
  KKudroK은 Docker·Kubernetes 컨테이너에서 일어난 침해사고를 메모리로 조사합니다.<br>
  컨테이너가 사라지거나 클러스터에 접근할 수 없어도, 노드와 Pod 메모리에 남은 흔적으로<br>
  어떤 워크로드에서 무엇이 실행됐는지 다시 그려냅니다.
</p>

<p align="center">
  <a href="#-도구">도구 🧰</a>
  ·
  <a href="#-volatility-플러그인">Volatility 플러그인 🧩</a>
  ·
  <a href="https://github.com/KKudroK/.github/blob/main/CONTRIBUTING.md">기여하기 🤝</a>
  ·
  <a href="https://github.com/KKudroK/.github/blob/main/CODE_OF_CONDUCT.md">행동 강령 📜</a>
</p>

---

## 🧰 도구

<p align="center">
  Pod·노드 메모리 &nbsp;→&nbsp; <b>kubeDump</b> 수집 &nbsp;→&nbsp; <b>KKrow</b> 분석 &nbsp;→&nbsp; CLI · AI 조사 · 웹 대시보드
</p>

<br>

<p align="center">
  <a href="https://github.com/KKudroK/kubeDump">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/logo-kubedump-dark.png">
      <img src="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/logo-kubedump.png" alt="kubeDump" width="420">
    </picture>
  </a>
</p>

<p align="center"><b>K8s 메모리 포렌식을 위한 프로세스 메모리·노드 커널 메모리 수집 도구</b></p>

실행 파일 하나(`kubedump`)로 지정한 Pod의 프로세스 메모리, 노드 커널 메모리, 또는 둘을 함께 수집합니다. 필요한 커널 페이지만 골라 담아 운영 중인 노드의 부담을 줄였습니다.

- **PodDump** — Pod UID 하나로 프로세스별 ELF Core와 manifest 생성 (Pod 최대 4개 동시)
- **KernelDump** — 커널 모듈 없이 고른 물리 메모리를 LiME 이미지로 저장
- 수집 결과는 `run.json` 하나에 정리

<p align="center">
  <img src="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/kubedump-architecture.png" alt="kubeDump 아키텍처: 중앙 실행부가 PodDump와 KernelDump를 실행하고 결과를 run.json에 모음" width="100%">
</p>

<p align="center">
  <a href="https://github.com/KKudroK/kubeDump">kubeDump →</a> &nbsp;·&nbsp; <a href="https://github.com/KKudroK/PodDump">PodDump →</a> &nbsp;·&nbsp; <a href="https://github.com/KKudroK/KernelDump">KernelDump →</a>
</p>

<br>

<p align="center">
  <a href="https://github.com/KKudroK/KKrow">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/logo-kkrow-dark.png">
      <img src="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/logo-kkrow.png" alt="KKrow" width="380">
    </picture>
  </a>
</p>

<p align="center"><b>K8s 메모리 포렌식을 위한 통합 분석 도구</b><br>Kubernetes 환경에서 메모리 속 실행 문맥을 선명하게.</p>

kubeDump로 모은 Pod 프로세스 메모리와 노드 커널 메모리를 `analysis.db`(SQLite) 하나로 묶어 분석합니다.

- 프로세스·소켓·파일·고루틴·Go 객체·복원 코드(CFG)·행위 흐름(프로비넌스) 추출
- `kkrow show` 읽기 전용 조회 명령 43개, VirusTotal 평판 조회
- `kkrow mcp` — 한국어로 묻고, 근거 번호가 붙은 답을 받는 AI 조사 셸 (LangGraph · FastMCP)
- 웹 대시보드 **KKrow-Dashboard** — 워크로드 관계, 프로비넌스 그래프, CFG, 네트워크, 지표

<p align="center">
  <img src="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/kkrow-architecture.png" alt="KKrow 아키텍처: kk-agent 대화·조사 계층과 Rust 분석·조회 엔진, GUI 대시보드" width="100%">
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/kkrow-mcp.png" alt="kkrow mcp: IP 지표와 VirusTotal 평판을 한국어로 답하는 화면" width="100%">
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/kkrow-gui-workload.png" alt="KKrow-Dashboard Workload Relation 화면" width="49%">
  <img src="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/kkrow-gui-provenance.png" alt="KKrow-Dashboard Provenance Graph 화면" width="49%">
</p>

<p align="center">
  <a href="https://github.com/KKudroK/KKrow">KKrow →</a> &nbsp;·&nbsp; <a href="https://github.com/KKudroK/KKrow-Dashboard">KKrow-Dashboard →</a>
</p>

---

## 🧩 Volatility 플러그인

<p align="center">
  Volatility 3에서 컨테이너를 들여다보는 플러그인 2종 — 쓰던 Volatility 3에 <code>-p</code>로 붙여 바로 씁니다.
</p>

<br>

<p align="center">
  <a href="https://github.com/KKudroK/docker-memory-analyzer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/logo-volatility-docker-dark.png">
      <img src="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/logo-volatility-docker.png" alt="volatility-docker" width="250">
    </picture>
  </a>
</p>

<h3 align="center">volatility-docker</h3>

<p align="center"><b>Docker 컨테이너 아티팩트를 메모리에서 분석하는 Volatility 3 플러그인</b></p>

Linux 메모리 이미지에서 Docker 컨테이너와 그 안의 프로세스·마운트·네트워크·권한·열린 파일을 찾아냅니다. 플러그인 하나(`linux.docker.Docker`)에 7가지 분석이 들어 있습니다.

- 컨테이너 흔적 탐지와 목록 — `--detector` `--ps`
- 마운트·네트워크·열린 파일 — `--inspect-mounts` `--inspect-networks` `--inspect-files`
- 권한·보안 설정과 태스크 소속 검증 — `--inspect-caps` `--container-tasks`

```bash
vol --offline -p . -s SYMBOLS -f MEMORY linux.docker.Docker --ps
```

<p align="center">
  📄 플러그인 개선 및 논문 투고 &nbsp;·&nbsp; <a href="https://github.com/KKudroK/docker-memory-analyzer">docker-memory-analyzer →</a>
</p>

<br>

<p align="center">
  <a href="https://github.com/KKudroK/volatility-K8s">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/logo-volatility-k8s-dark.png">
      <img src="https://raw.githubusercontent.com/KKudroK/.github/main/profile/assets/logo-volatility-k8s.png" alt="volatility-k8s" width="150">
    </picture>
  </a>
</p>

<h3 align="center">volatility-k8s</h3>

<p align="center"><b>Linux 노드 메모리 덤프에서 Kubernetes 워크로드를 조사하는 Volatility 3 플러그인</b></p>

덤프 속 프로세스를 컨테이너·Pod와 이어 줍니다. 클러스터가 내려간 뒤에도 덤프와 심볼 파일(ISF)만으로 Pod 활동을 확인할 수 있습니다.

- 워크로드 식별 — `--get-pods` `--describe-pods`
- 프로세스·보안 — `--container-process-tree` `--pod-isolation` `--effective-security-context`
- 파일·스토리지 — `--pod-volumes` `--pod-file-access` `--recover-pod-files`
- 네트워크·Service — `--pod-network` `--pod-sockets` `--service-dns` `--service-backends`

```bash
vol --offline -p ./plugins -s "$ISF" -f "$DUMP" volatility-k8s --get-pods
```

<p align="center">
  <a href="https://github.com/KKudroK/volatility-K8s">volatility-k8s →</a>
</p>

---

## 👋 함께하기

버그 제보, 기능 제안, 코드 기여 모두 환영합니다. 각 저장소의 이슈와 PR로 남겨 주세요.<br>
참여 전에 [기여 가이드](https://github.com/KKudroK/.github/blob/main/CONTRIBUTING.md)와 [행동 강령](https://github.com/KKudroK/.github/blob/main/CODE_OF_CONDUCT.md)을 확인해 주세요.
