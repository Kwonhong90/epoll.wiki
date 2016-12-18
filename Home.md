## Epoll 을 이용한 파일 전송 프로젝트

Github addr : https://github.com/Kwonhong90/epoll

### 다중 클라이언트와 파일 전송을 non-blocking 한 방법으로 진행하는 서버와 클라이언트를 만들고자 함.

### 전체 프로그램의 시나리오
![](https://github.com/Kwonhong90/epoll/blob/master/img1.png)

### 서버와 클라이언트의 통신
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