# Bateria sem fio

Mostra na bandeja do Windows a % de bateria de aparelhos sem fio: mouse Redragon (receptor 2.4G), Logitech e Bluetooth que informam bateria ao Windows. Avisa em 50%, 25%, 20% e 5%.

Compilar:

```powershell
& "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\csc.exe" /target:winexe /optimize /out:BateriaSemFio.exe /r:System.Windows.Forms.dll /r:System.Drawing.dll BateriaSemFio.cs
```

Baseado em [redragon-m999-battery](https://github.com/phfreitasf/redragon-m999-battery) (MIT, ver `LICENSE-redragon-m999-battery.txt`).
