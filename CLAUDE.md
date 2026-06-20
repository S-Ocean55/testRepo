# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

GitHub Pages 테스트 저장소입니다. 정적 웹 페이지를 GitHub Pages로 배포하는 것을 목적으로 합니다.

## GitHub Pages 배포

- 저장소: https://github.com/S-Ocean55/testRepo
- 배포 URL: https://s-ocean55.github.io/testRepo/
- 배포 방식: `main` 브랜치의 루트 또는 `docs/` 폴더를 GitHub Pages 소스로 설정

## 개발 흐름

```bash
# 변경사항 커밋 후 푸시하면 GitHub Pages에 자동 반영
git add .
git commit -m "메시지"
git push origin main
```

## 구조 규칙

- 진입점: `index.html` (루트)
- 정적 파일(CSS, JS, 이미지)은 각각 `css/`, `js/`, `assets/` 폴더에 배치
- GitHub Pages는 Jekyll을 기본 처리기로 사용하므로, Jekyll 무시가 필요하면 루트에 `.nojekyll` 파일 추가
