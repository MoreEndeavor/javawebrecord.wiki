## 1、理解RequestDispatcher两个方法
在该工程中，用“登录”这样一个场景演示RequestDispatcher中forward()和include()方法的异同，若登录成功则使用forward()方法转发到welcome这个servlet中，这时“控制”也传递给了welcome，比如method应该是post则在welcome中也应该调用doPost()方法；若登录失败则使用include()方法将登录页的响应信息包含到当前响应中（因为需要引导用户再次登录），同时本响应中也有错误提示，最终呈现给用户的是登录页和错误提示，这就是所谓include()的作用。
## 2、关于“getOutputStream() has already been called”
关于“getOutputStream() has already been called”问题，下面的报错信息并非源于本工程，只是用来说明问题的，凡在req.getRequestDispatcher("xxx").forward(req, resp)或者include(req, resp)之后再调用用resp.getWriter()就会报下面的错误，可以从[这里](https://blog.csdn.net/qq_40279809/article/details/86737104)了解下发生该问题的大致原因，位置互换的话就没有该错误了。
```01-Apr-2020 15:12:25.568 严重 [http-nio-8080-exec-2] org.apache.catalina.core.StandardWrapperValve.invoke Servlet.service() for servlet [CookieLogin] in context with path [/cookiepro] threw exception
 java.lang.IllegalStateException: getOutputStream() has already been called for this response
	at org.apache.catalina.connector.Response.getWriter(Response.java:583)
	at org.apache.catalina.connector.ResponseFacade.getWriter(ResponseFacade.java:211)
	at com.liu.futuretech.CookieLogin.doPost(CookieLogin.java:23)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:661)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:742)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:231)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:166)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:52)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:193)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:166)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:199)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:96)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:493)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:137)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:81)
	at org.apache.catalina.valves.AbstractAccessLogValve.invoke(AbstractAccessLogValve.java:660)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:87)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:343)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:798)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:66)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:808)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:1498)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:49)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:61)
	at java.lang.Thread.run(Thread.java:748)```
## 3、理解sendRedirect方法
HttpServletResponse接口提供了sendRedirect方法:
```public void sendRedirect(String URL) throws IOException```
该方法可以用来把response重定向到另一个resource，可以是servlet、jsp或html，参数支持相对路径和绝对路径。