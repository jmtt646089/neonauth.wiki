Welcome to the neonauth wiki!

备份 \"build": "npm install @neondatabase/neon-js react-router-dom && npm list @neondatabase/neon-js && npm list | grep neon && tsc -b && vite build",

# Components Reference
https://neon.com/docs/auth/reference/ui-components  

\<RedirectToSignIn />  
https://better-auth-ui.com/components/redirect-to-sign-in  
automatically redirects unauthenticated users to the sign-in page. If the user is already authenticated, this component will render nothing and allow the user to view the content normally  

代码在这里  
https://github.com/better-auth-ui/better-auth-ui/blob/main/src/components/redirect-to-sign-in.tsx  

# Sign in with Google Button 按钮的代码  
AuthView -> Provider Button ->  
https://github.com/better-auth-ui/better-auth-ui/blob/main/src/components/auth/provider-button.tsx  
onClick={doSignInSocial}   
！不需要修改代码，不需要写click事件代码，后台route handler，因为用这个AuthView组件方式，所有的处理是UI组件built-in的功能



# 浏览器输入域名后最先访问的是静态网站？ or 后台Workers?
domain -> static assets main.tsx - click button - fetch api - workers.js hono app route handler - response
-> button click fetch -> display on button.innerText  
see https://github.com/jmtt646089/vite-react-template/blob/main/src/react-app/App.tsx

## App.tsx  
\<button  onClick={() => {fetch("api/auth/get-session").then((res) => res.json() as Promise<{ name: string }>).then((data) => console.log(data));}}> 
haha haha
</ button>  

## index.ts  
app.get('api/auth/get-session', async (c) => {
  console.log("success - get session");
  return c.json({ message: 'Success - get session' });
});  

Chrome 点击按钮 DevTools - Network面板可以看到response		