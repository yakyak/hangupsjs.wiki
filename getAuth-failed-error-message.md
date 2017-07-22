Hey folks, 

Got this strange response. I use https://www.googleapis.com/auth/plus.login scope, because https%3A%2F%2Fwww.google.com%2Faccounts%2FOAuthLogin Google won't accept.  

> 2017-07-22 12:05:42 DEBUG requesting refresh token
> 2017-07-22 12:05:42 DEBUG auth with code success
> 2017-07-22 12:05:42 DEBUG attempt to get session cookies ya29.GmCQBIm5mHiERSQPIj3-> TRttWGEh07yKamTZZGoZKlkbEDjGhCtW4fxTXXL_15ZqxKCUECIBtf9Pn0jlU05zVCczUC4UV9U1e0cJiaTjivrU3ftnIOTrnHWWz8hIMwExb0k
> 2017-07-22 12:05:42 DEBUG requesting uberauth
> 2017-07-22 12:05:43 ERROR getAuth failed { [Error: Forbidden] code: 403, message: 'Forbidden', body: > 'Error=badauth\n' }
> 2017-07-22 12:05:43 DEBUG emit connect_failed { [Error: Forbidden] code: 403, message: 'Forbidden', body: 'Error=badauth\n' }

> /Users/max/projects/js/node_modules/q/q.js:155
>                throw e;
>                ^
> Error: Forbidden


