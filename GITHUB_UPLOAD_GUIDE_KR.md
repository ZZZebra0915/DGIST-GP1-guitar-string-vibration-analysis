# GitHub 업로드 가이드

이 폴더는 기존 저장소 이름인 `guitar-string-vibration-analysis`에 바로 올릴 수 있도록 정리된 버전입니다.

## 1. ZIP 압축 풀기

다운로드한 ZIP 파일을 먼저 압축 해제합니다.

중요: ZIP 파일 자체를 GitHub에 올리지 말고, 압축을 푼 뒤 폴더 안의 파일과 폴더를 올려야 합니다.

## 2. GitHub 저장소로 이동

기존에 만든 저장소로 이동합니다.

```text
ZZZebra0915 / guitar-string-vibration-analysis
```

## 3. 파일 업로드

저장소 화면에서 다음 순서로 진행합니다.

```text
Add file → Upload files
```

또는 빈 저장소 화면이라면:

```text
uploading an existing file
```

을 클릭합니다.

## 4. 올릴 파일

압축을 푼 폴더 안의 아래 항목을 전부 선택해서 업로드합니다.

```text
README.md
GITHUB_UPLOAD_GUIDE_KR.md
.gitignore
assets/
data/
docs/
report/
```

## 5. Commit changes

업로드가 끝나면 아래쪽의 commit message에 다음처럼 적습니다.

```text
Update project report files
```

그 다음 `Commit changes` 버튼을 누르면 됩니다.

## 6. README 충돌이 생길 경우

이미 GitHub에 `README.md`가 있다면 충돌이 날 수 있습니다. 그 경우에는 기존 `README.md`를 삭제하거나, 새 `README.md`의 내용을 복사해서 기존 파일에 붙여넣으면 됩니다.

## 7. 확인할 것

업로드 후 저장소 첫 화면에 다음 제목이 보여야 합니다.

```text
Physical Analysis of Guitar String Vibrations
Effects of Plucking Position on Timbre and Harmonic Content
```

그리고 `docs/full_report.md`를 클릭하면 GitHub에서 보고서 전체 내용을 바로 읽을 수 있습니다.
