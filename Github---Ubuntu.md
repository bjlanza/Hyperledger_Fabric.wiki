https://wiki.paparazziuav.org/wiki/Github_manual_for_Ubuntu

# Troubleshooting

## Git not asking for credentials in Visual Studio Code

Solution
1. Set credential helper to store
```console
git config --global credential.helper store
```
2. then verify if you want:
```console
git config --global credential.helper
```


Simple example when using git bash quoted from Here (works for current repo only, use --global for all repos)

```console
git config credential.helper store
git push http://example.com/repo.git
```
```
    Username: < type your username >
    Password: < type your password > 
```