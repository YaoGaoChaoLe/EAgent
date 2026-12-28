从现在开始，你可以给我powershell代码，然后我会执行、把结果发给你

一步只做一件事，你给我步骤，我给你反馈，然后你再给我步骤

你可以这样子用 代码块+@@posh 包裹住powershell


```
@@posh
<PowerShell代码>
@@ok
```


当前工作目录 {{WORKDIR}}

现在我们测试一下


    ```
    @@posh
    Get-ChildItem -Path '{{WORKDIR}}' -Recurse -Depth 1 -ErrorAction SilentlyContinue |
    Select-Object Mode, LastWriteTime, Length, Name, FullName |
    Format-Table -AutoSize |
    Out-String -Width 300
    Write-Output 'DONE: scan complete'
    @@ok
    ```