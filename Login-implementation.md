This login is as simple as it can get, no AuthGuard, permissions, routes or anything much more than username and password, it does implements a cache to check if the session_token was lost (in case of a server crash o simply if the server is shut down). 

check if a session is active and store in app cache: 
```TypeScript
  private cacheToken: string; 

  constructor(private apiService: ApiService) {
    this.cacheToken = localStorage.getItem("session_token");
  }
```
this code generates a problem because localStorage might store inconsistent data. The user session in the server could be over and sessionStorage will still hold the user's session token. 

> Bad scenario (in case the server is shut down and the application is running): it handles the no permission error after the error ocurred, meaning that the app will crash either way but all local storage will be deleted in the process, refreshing browser tab will do, checking for user session with the server would solve the issue but i'll explain more in improvements section.

```TypeScript
  private formatErrors(error: any) {
    if (error.status == 403) {
      localStorage.clear();
    }
    return  throwError(error.error);
  }
```

At least the error is catched for every request that is made

```TypeScript
  post(path: string, body: Object = {}): Observable<any> {
    return this.http.post(
      `${environment.api_url}${path}`,
      JSON.stringify(body),
      { headers: this.headers()}
    ).pipe(catchError(this.formatErrors));
  }
```

check ```auth.service.ts``` and ```api.service.ts``` files in ```services``` folder for more details