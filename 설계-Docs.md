### 2022.09.29 최초 기획  
동지들과 야간 자율학습 인증 스터디를 주최하다 급 기획해봄.  

![제목 없는 다이어그램 drawio](https://user-images.githubusercontent.com/61870748/193047000-8da4e42f-5038-48b8-bbb7-a6fc55f708fb.png)


### 2022.10.07 목표 기능

- 회원 가입
  1. 카카오톡으로 가입한다
  2. 닉네임을 입력 받는다
- 인증 페이지(채팅방) 개설
  1. 그룹장이 채팅방을 개설한다
  2. 멤버가 입장한다
- 인증 글 등록
  1. 누군가 인증글을 등록한다 : 시간, 벌금
  2. 멤버는 참여 등록을 한다
- 인증 안내 알람
  1. 시간이 되면 참여 멤버에게 알람을 보낸다
  2. 인증 버튼을 클릭한다
  3. 인증 시간이 지나면 미참여자 리스트를 보여준다

### 2022.10.07 ERD
```mermaid
erDiagram
    MEMBER ||--o{ POST: is
    POST || --o{ ROOM: is
    ROOM ||--o{ CHECKIN: is
    MEMBER ||--o{ ROOM: is
    ROOM ||--o{ CHAT:is
    CHAT {
      string room_id
      string sender_id
      datetime message_time
    }
    MEMBER{
      string id
      string nickname
    }
    POST{
      datetime post_time
      string fine_description
      string writer
      string checkin_id
    }
    ROOM {
      string title
      string room_owner_id
      string member_id
    }
    CHECKIN {
      string checkin_id
      datetime check_in_time
      string participant_id
      boolean success
    }
```