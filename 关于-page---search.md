Welcome to the WeCareer wiki!

如果简单的直接在 html 上面把 paging 和 filter 揉到一起容易出现 filter 之后页面数量不变，相当于是每一个页面进行 filter。 

解决方法：
>1.把 filter 放到 controller 里面，return 的是 search 之后的结果 array，在页面上面只做 paging