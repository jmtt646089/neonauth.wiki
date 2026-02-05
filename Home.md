Welcome to the neonauth wiki!

\"build": "npm install @neondatabase/neon-js react-router-dom && npm list @neondatabase/neon-js && npm list | grep neon && tsc -b && vite build",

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




# 浏览器输入域名后最先访问的是静态网站？ or 后台Workers?
domain -> static assets main.tsx - click button - fetch api - workers.js hono app route handler - response
-> button click fetch -> display on button.innerText  
see https://github.com/jmtt646089/vite-react-template/blob/main/src/react-app/App.tsx



