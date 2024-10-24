## ssh key vs https token

troubleshooting log
```
(base) mb@mb:~/git/glsl_testfield$ git push
Enumerating objects: 17, done.
Counting objects: 100% (17/17), done.
Delta compression using up to 12 threads
Compressing objects: 100% (9/9), done.
Writing objects: 100% (9/9), 868 bytes | 289.00 KiB/s, done.
Total 9 (delta 5), reused 0 (delta 0), pack-reused 0
Password for 'https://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@github.com': 
error: RPC failed; HTTP 401 curl 22 The requested URL returned error: 401
send-pack: unexpected disconnect while reading sideband packet
fatal: the remote end hung up unexpectedly
Everything up-to-date

(base) mb@mb:~/git/glsl_testfield$ ssh -T git@github.com
Hi Serbipunk! You've successfully authenticated, but GitHub does not provide shell access.

(base) mb@mb:~/git/glsl_testfield$ git remote -v
origin  https://ghp_xxx@github.com/Serbipunk/glsl_testfield.git (fetch)
origin  https://ghp_xxx@github.com/Serbipunk/glsl_testfield.git (push)

(base) mb@mb:~/git/glsl_testfield$ git remote set-url origin git@github.com:Serbipunk/glsl_testfield.git

(base) mb@mb:~/git/glsl_testfield$ git push
Enumerating objects: 17, done.
Counting objects: 100% (17/17), done.
Delta compression using up to 12 threads
Compressing objects: 100% (9/9), done.
Writing objects: 100% (9/9), 868 bytes | 289.00 KiB/s, done.
Total 9 (delta 5), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (5/5), completed with 5 local objects.
To github.com:Serbipunk/glsl_testfield.git
   fc55cdb..0e49aac  main -> main

```



## access token authentication

https://levelup.gitconnected.com/fix-password-authentication-github-3395e579ce74

https://1drv.ms/b/s!AlX4pw_yn-5RmQ-T2fWQVWuqo2Oe?e=D79iSP

@23112023

https://techglimpse.com/git-push-github-token-based-passwordless/

push like:

`git push https://<GITHUB_ACCESS_TOKEN>@github.com/<GITHUB_USERNAME>/<REPOSITORY_NAME>.git`


