
# 1. Delay in sending an "OK" response back to the client<br>
There was a slight delay(1.2 seconds) between sending a request to the server and receiving an OK back from the server as Raspberry Pi switched to doing it's IO Job after receiving the request. <br><br>
<b>Solution: </b> Used Multithreading to create a new thread that does it's IO job and the other thread returns an "OK" back to the client. <a href="https://stackoverflow.com/questions/48994440/execute-a-function-after-flask-returns-response">Stack Overflow</a>
