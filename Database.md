## Schema

![Komma_diagram](https://user-images.githubusercontent.com/67224427/105476097-8eea8d80-5ce3-11eb-8bff-d6663b340c7a.png)

### Schema Description

- users: 유저의 정보를 담고있는 테이블. 비밀번호는 해싱(salt Column) 후 암호화하여 저장.
- playlist: 유저가 저장한 플레이리스트가 담겨있는 테이블. users - playList (1:N) / playList - saveSong (1:N)
- saveSong: 유저가 저장한 플레이리스트의 음원이 담겨있는 테이블.
- songList: Client에 뿌려줄 전체음원이 담겨있는 테이블.