# NodeJS

Build scalable network applications use JS on server

ex. Websocket server, File upload, Ad server, Real-Time Data App

***

Blocking vs Non-Blocking

* Blocking example: 

  1.Read file

  2.Print the contents of the file

  3.Do something else 

一定先讀檔讀完，接著才能輸出內容，不能讀到一半就印出內容，也不能跑去做其他事

* Non-Blocking example:

  Read file

  ---  whenever complete, print contents  >> this is a "Callback"

  Do something else

讀檔，此時先將這個request放進queue裡(等待讀完)，先去做別的事情，當讀檔完則跳回來進行內容輸出

所以這正是所謂 Callback， 一個Event Trigger的概念

然而看似平行化處理，但事實上NodeJS是個single-thread server







source: https://www.youtube.com/watch?v=GJmFG4ffJZU

***
