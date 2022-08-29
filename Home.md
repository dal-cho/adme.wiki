Welcome to the ADME wiki!
## 소개

쉽게 잊혀지는 소중한 ‘나’의 일상,

쉽게 표현 할 수 없는 ‘나’의 내면,

이제 ‘나’를 기록하세요.

<br>

## 개발기간

<br>

## 코드
- Login (회원가입 및 로그인)                                                                  

   [[Project] - 로그인 코드](https://lu-delight.tistory.com/571) , [[Project] - 회원가입](https://lu-delight.tistory.com/572)

   LoginController, User, LoginDto, SignupRequestDto, UserRepository, UserDetailsimpl, UserDetailsServiceImpl, WebSecurityConfig, UserService, CustomAuthFailureHandler, UserServiceTest  

                                                                                                                            

- Registry (게시글 저장)                                  

   [[Project] - Registry 코드 정리 - back (+ 페이징)](https://lu-delight.tistory.com/542) ,  [[Project] - Registry 코드 정리 - front (+ 페이징)](https://lu-delight.tistory.com/543) ,    

   [[Project] - paging test 코드 보기(검증x)](https://lu-delight.tistory.com/546)

   RegistryController, Registry, RegistryDto, RegistryRepository, RegistryService, PagingResult,

   RegistryRepositoryTest, PagingH2Test, RegistryPagingTest, RegistryServiceTest                      

 

- 채팅(websocket)                                                                                        

   [[Project] - 웹소켓 기본 코드](https://lu-delight.tistory.com/555) , [[Project] - 웹소켓 - 상대방과 나 구분하기](https://lu-delight.tistory.com/554)

   WebSocketConfig, WebSocketController, WebsocketService

          

- Comment(crud)

   [[Project] - 댓글 test 코드](https://lu-delight.tistory.com/575)  ,  [[Project] - 댓글 crud 코드](https://lu-delight.tistory.com/583)

    CommentController, Comment, CommentDto, CommentRepsotiroy, CommentService,

    CommentServiceTest                                                             



- TenSeconds(동영상 업로드)

    TenSecondsController, Tenseconds, VideoDto, TenSecondsRepository, TenSecondsService,

    TenSecondsTest, UserVideoIntergrationTest