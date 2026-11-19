# Project Purpose
이 프로젝트는 내가 공부하고 경험한 것들에 대해 기록하는 공간입니다. 회사일을 하면서 또는 책을 보거나 문서를 보고 개인적으로 공부하면서 배운 내용들을 기록하고 필요한 내용들에 대해 요약 정리한 기록들이 존재한다. 이 프로젝트는 현재 Hugo 를 통해 빌드되어 github.io 에 포스트 하고 있다. 내가 일을 하면서 가장 소중히 여기는 자산중 하나다.  

## Folder Structure
이 프로젝트는 Hugo를 통해 빌드한다. 컨텐츠는 `content` 하위 폴더에 존재하고, 이미지 파일들은 `static/assets/` 하위에 존재한다.  

- `content/book`는 내가 도서를 읽고 정리한 곳이다. 
- `content/it`는 주로 내가 업무 관련된 내용을 공부하고 정리하는 곳이다. 
- `content/it/incubator`는 주로 작성중인 글(완료되지 않은 글)이 있는 곳이다. 완성되면 각 카테고리로 알맞게 옮겨야하는데 사용자에게 물어본다.  
- `static/assets` 하위 폴더는 적절하게 사용자의 기존 폴더구조를 보고 이미지 파일을 분류한다.  

## Rules
- Don't delete files under the `content/` without my permission.
- When user request to commit and push to git repositories, then you must use commit.sh script. it needs to add files for apply separately. (never use --no-verify options for git commit)
- All of subagents run background as a default. Only user request foreground they run foreground.

## 신규 글 작성
반드시 `incubator/0000-12-31-template.md` 템플릿 파일을 이용하여 작성한다. 신규 글 작성 요청은 반드시 incubator 파일에서 template 파일을 이용하여 신규로 생성한다.  