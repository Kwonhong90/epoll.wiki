## Epoll 을 이용한 파일 전송 프로젝트

Github addr : https://github.com/Kwonhong90/epoll

### 실행방법

server 와 client 20개를 각 폴더에 넣고 컴파일
<pre>
gcc -o server server.c
gcc -o client client.c
</pre>

server 실행
<pre>
./server
</pre>

각 client 실행
<pre>
./client localhost 9000
또는 우분투 기준
./client 127.0.0.1 9000
</pre>
### 다중 클라이언트와 파일 전송을 non-blocking 한 방법으로 진행하는 서버와 클라이언트를 만들고자 함.

### 전체 프로그램의 시나리오
![](https://github.com/Kwonhong90/epoll/blob/master/img1.png)

### 서버와 클라이언트의 동작 방식

먼저 Server는 20개의 클라이언트가 들어오기 전 까지는 클라이언트의 접속만을 체크하고 있으며 만약 20개의 클라이언트가 처음 들어온 경우 각 클라이언트에 '$' 메세지를 보내게 된다.
<pre>
<code>
if((nfds >= 20) && (isFirst == 1)){
            userpool_send("$");
            isFirst = 0;
}
</code>
</pre>


'$'를 받은 클라이언트는 각자의 파일을 읽어 서버에 전송하고 서버에서는 이 받은 내용을 클라이언트에 브로드캐스트하는 과정을 지속한다.
클라이언트는 모든 전송을 완료했을 경우 '@'를 보내게 되고 서버에서 '@'를 받은 경우 완료된 클라이언트의 수를 체크하여 20개가 모두 완료된 경우 종료.

<pre>
<code>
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
</code></pre>

### 구현의 문제점
사실 non-blocking 으로 구현하는 것에 실패하여 현재 코드에는 모든 클라이언트가 파일을 다 보낸 상황에서 서버가 브로드캐스팅 하는 형태로 프로그램을 작성하였다.
조금 더 epoll 에 대해 이해하고 작성했으면 완성을 할 수 있지 않았을까하는 아쉬움이 있다.