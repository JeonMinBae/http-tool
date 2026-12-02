# 컬렉션과 폴더

요청은 컬렉션 안에 파일로 저장한다. 컬렉션은 디스크의 폴더이고, 폴더 안의 하위 폴더가 그대로 트리의 폴더가 된다. 파일 형식은 [저장 구조](../storage.md).

## 컬렉션 열기와 닫기

- 사이드바의 폴더 아이콘(Open collection folder)으로 폴더를 고른다. `collection.yaml`이 없으면 만든다.
- 여러 컬렉션을 동시에 열 수 있다. 열린 컬렉션 목록은 재시작 시 복원되고, 폴더가 사라졌으면 알려준다.
- 컬렉션 우클릭 → Close Collection으로 닫는다. 폴더는 지워지지 않는다. 저장하지 않은 탭이 있으면 확인한다.

## 새 컬렉션 만들기

- 사이드바 상단의 New collection 버튼(폴더 열기 버튼 옆)이나, 컬렉션이 없을 때 보이는 "Create a new collection" 링크로 시작한다.
- 이름을 입력하고 상위 폴더를 고르면 `<상위 폴더>/<이름>/collection.yaml`을 만들어 컬렉션으로 연다.
- 같은 이름의 폴더가 이미 있으면 덮어쓰지 않고 오류 토스트로 알린다. 이름 입력이나 폴더 선택을 취소하면 아무 일도 하지 않는다.

## 트리 조작

**컬렉션 메뉴:** New Request, New WebSocket, New Folder, Collection Settings, Run Collection, Export…, Open in File Manager, Copy Path, Close Collection

**폴더 메뉴:** New Request, New WebSocket, New Folder, Folder Settings, Run Folder, Open in File Manager, Rename, Duplicate, Export…, Copy Path, Delete

**요청 메뉴:** Rename, Duplicate, Export…, Copy Path, Delete

- 항목을 만들면 상위 폴더가 자동으로 펼쳐지고, 요청은 바로 탭으로 열린다.
- **드래그앤드롭:** 폴더 위에 놓으면 그 안으로 이동하고, 항목 사이에 놓으면 순서가 바뀐다. 다른 폴더로 옮기면 파일이 실제로 이동한다.
- 이름 변경은 화면 이름(`name`)과 파일·폴더 이름을 함께 바꾼다. 열린 탭은 새 경로를 따라간다.
- 사이드바 요청·WebSocket·폴더에 포커스를 두면 `Ctrl+D`(macOS `⌘D`)로 복제하고 `F2`로 이름을 바꾼다. 우클릭 메뉴에도 단축키가 표시된다.
- `F5` 또는 `Ctrl+R`(macOS `⌘R`)은 열린 컬렉션의 파일 목록을 디스크에서 다시 읽는다. 웹뷰를 재로딩하지 않고 열린 탭의 초안·응답을 유지한다.
- 요청·WebSocket 편집기의 URL 위 **이름 필드**에서도 바로 바꿀 수 있다. Enter 또는 포커스를 벗어나면 화면 이름과 파일 이름을 즉시 바꾸고, 저장하지 않은 다른 편집 내용은 그대로 둔다. Esc는 취소이고, 비었거나 그대로면 무시한다. 아직 저장하지 않은 요청은 파일 없이 초안의 이름만 바뀐다.
- Open in File Manager는 컬렉션·폴더를 OS 파일 관리자로 연다. 열린 컬렉션 안의 폴더만 열 수 있다.
- 삭제는 확인 후 파일·폴더를 지운다. 열린 탭은 닫히지만, 저장하지 않은 변경이 있는 요청 탭은 "저장되지 않은 요청"으로 남아 내용을 잃지 않는다.
- 드래그앤드롭은 같은 컬렉션 안에서만 된다. 컬렉션 이름 위에 놓으면 루트로 옮긴다.
- 컬렉션·폴더 행에 마우스를 올리면 `…` 옆에 톱니바퀴 버튼이 보이고, 누르면 Collection Settings·Folder Settings를 바로 연다.
- 빈 컬렉션에는 `+ Add a request` 링크가 보인다.
- Copy Path는 컬렉션·폴더·요청 파일의 절대 경로를 클립보드에 복사한 뒤 토스트로 알린다. 복사에 실패해도 토스트로 알린다.
- 만들기·이름 변경·복제·삭제·이동·저장이 실패하면 오류 내용을 토스트로 알린다(5초).
- 읽을 수 없는 파일이 있으면 컬렉션 이름 옆에 `⚠ 개수`가 표시되고, 마우스를 올리면 파일과 오류 내용이 보인다.

## 저장

- 저장하지 않은 새 요청(⌘N, cURL 가져오기, 히스토리에서 연 요청)을 ⌘S로 저장하면 Save As 대화상자에서 컬렉션·폴더와 이름을 고른다.
- 저장된 요청은 ⌘S로 같은 파일에 덮어쓴다.
- 앱 밖에서 파일을 고쳤다면 트리를 다시 읽을 때 반영된다. 실시간 파일 감시는 하지 않는다.

## 컬렉션·폴더 설정

Collection Settings / Folder Settings 탭에서 다음을 설정한다.

- **Auth** — 하위 요청이 `inherit`일 때 쓰는 인증. [인증](auth.md)
- **Scripts** — 하위 요청 전송 전후에 실행되는 스크립트. [스크립트](scripts.md)
- **Variables** (컬렉션만) — 컬렉션 변수. [변수와 환경](variables.md)
