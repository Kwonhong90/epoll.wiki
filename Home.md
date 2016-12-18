### Epoll 함수를 이용한 파일 전송 프로젝트

Github addr : https://github.com/Kwonhong90/epoll/

기존 셀렉트를 이용했던 파일전송 시스템을 epoll 이라는 새로운 함수를 이용하여 non-blocking 으로 다중 클라이언트의 요청을 처리하는 프로그램을 만들고자 했다.

전체 프로그램의 동작 시나리오
![]( https://github.com/Kwonhong90/epoll/server&client.png)
![](server&client.png)

서버는 클라이언트가 20개가 되기 전까지는 아무일도 하지 않는다.
클라이언트는 서버가 $를 주기 전 까지는 아무 일도 하지 않고 대기한다.

만약 클라이언트가 20개가 다 들어왔다면 서버는 모든 클라이언트에게 @를 브로드캐스트 한다.

<if((nfds >= 20) && (isFirst == 1)){
            userpool_send("$");
            isFirst = 0;
}>

'$'를 받은 클라이언트는 각자의 파일을 읽어 서버에 전송하고 서버에서는 이 받은 내용을 클라이언트에 브로드캐스트하는 과정을 지속한다.
클라이언트는 모든 전송을 완료했을 경우 '@'를 보내게 되고 서버에서 '@'를 받은 경우 완료된 클라이언트의 수를 체크하여 20개가 모두 완료된 경우 종료.

if(message[0] == '$'){                
    fin = fopen("input.txt", "r");
    while(1) {
        int n;
        n = fread(buf, 1, 128, fin);
        if (n <= 0) 
            break;
        if (send(s, buf, n, 0)<=0) {
            printf("send error\n");
            break;
        }
    }
                    
    strcpy(buf, "@");
    send(s, buf, n, 0);
    fclose(fin);
}
