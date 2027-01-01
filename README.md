[![Windows 11 • 10](https://img.shields.io/badge/Windows-11%20%E2%80%A2%2010-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/pt-br/windows)
[![Arquitetura 64 bits (x64)](https://img.shields.io/badge/Arquitetura%2064%20bits-x64-6354CC?style=for-the-badge&logo=windows&logoColor=white)](https://learn.microsoft.com/pt-br/windows-server/remote/remote-desktop-services/remotepc/uninstall-remote-desktop-connection)
[![Versão oficial](https://img.shields.io/badge/Vers%C3%A3o%20oficial-10.0.26100.1-00D26A?style=for-the-badge)](https://go.microsoft.com/fwlink/?linkid=2247659)
[![Licença Microsoft Original](https://img.shields.io/badge/Licen%C3%A7a-Microsoft%20Original-8C8C8C?style=for-the-badge&logo=microsoft&logoColor=white)](https://www.microsoft.com)

# MSTSC – Cliente de Área de Trabalho Remota (mstsc.exe) para Windows 11/10

Algumas instalações do Windows 11 (e também do Windows 10) simplesmente não possuem mais o executável clássico **mstsc.exe**, localizado em `C:\Windows\System32`.  
Mesmo com o recurso “Cliente de Área de Trabalho Remota” marcado como instalado, o binário pode desaparecer sem explicação clara.

Em meu caso, o mstsc havia sumido completamente. Tentei tudo:
- Recursos opcionais
- SFC /scannow
- DISM
- Até IAs

Nada funcionou. A Microsoft voltou a publicar o instalador oficial. O download recomendado é a fonte atual da Microsoft, não a cópia antiga guardada neste repositório.

---

## Download recomendado

Use o instalador oficial atual da Microsoft (64 bits / x64), versão **10.0.26100.1**:

[![Download oficial Microsoft](https://img.shields.io/badge/DOWNLOAD%20OFICIAL%20MICROSOFT%2064--bit-0066CC?style=for-the-badge&logo=windows&logoColor=white)](https://go.microsoft.com/fwlink/?linkid=2247659)

- Instalador x64: [https://go.microsoft.com/fwlink/?linkid=2247659](https://go.microsoft.com/fwlink/?linkid=2247659)
- Guia oficial em português: [Desinstalar e reinstalar o aplicativo Área de Trabalho Remota](https://learn.microsoft.com/pt-br/windows-server/remote/remote-desktop-services/remotepc/uninstall-remote-desktop-connection)
- Guia oficial em inglês: [Uninstall and reinstall the Remote Desktop Connection app](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remotepc/uninstall-remote-desktop-connection)

Outras arquiteturas, conforme a documentação da Microsoft:
- Windows 32 bits (x86): [https://go.microsoft.com/fwlink/?linkid=2247660](https://go.microsoft.com/fwlink/?linkid=2247660)
- Windows ARM64: [https://go.microsoft.com/fwlink/?linkid=2247577](https://go.microsoft.com/fwlink/?linkid=2247577)

**SHA-256 do instalador oficial atual (x64, 10.0.26100.1):**

`B3F79EB8432F5C1EBED1E3BAE254541AA87839CDFBCFF4ADD392538B88C46021`

---

## Cópia neste repositório

`Remote-Desktop-Connection-Installer.exe` permanece neste repositório. É uma **cópia antiga assinada** do instalador Microsoft 64 bits, versão **10.0.25989.1000**.

Essa cópia **não** é o download recomendado. O pacote oficial atual é a versão **10.0.26100.1**, publicada no link da Microsoft acima.

- Restaura `mstsc.exe`, `mstscax.dll` e as dependências do cliente clássico
- Instalação offline e silenciosa
- Assinado digitalmente por Microsoft Corporation

**SHA-256 da cópia antiga neste repositório (10.0.25989.1000):**

`45F8D6C736CAAB6BFBB9A1AE3897781B8694EA8607750AA192AADA8DADBF7931`

**Como verificar no PowerShell:**
```powershell
Get-FileHash .\setup.exe -Algorithm SHA256
Get-FileHash .\Remote-Desktop-Connection-Installer.exe -Algorithm SHA256
```

Compare o hash com o valor da fonte que você baixou: o instalador oficial atual ou a cópia antiga deste repositório.

---

## Como instalar (2 minutos)

1. Baixe o instalador oficial atual da Microsoft pelo link acima
2. Clique com o botão direito → **Executar como administrador**
3. Aguarde a instalação silenciosa
4. Reinicie o PC (ou mate o `explorer.exe`)
5. `Win + R` → digite `mstsc` → **pronto!**

A Microsoft também documenta a instalação pelo Prompt de Comando com `setup.exe`.

## Aviso importante
- Prefira o instalador publicado hoje pela Microsoft.
- A cópia deste repositório é um build antigo assinado pela Microsoft Corporation.
- Sempre verifique o hash e a assinatura antes de executar.
- Evite fontes não confiáveis.

## Fontes e créditos

- Microsoft (instalador e documentação oficiais)
- IT Trip (guias que ajudaram quando o fwlink estava indisponível): [português](https://pt.ittrip.xyz/windows/rdp/reinstalar-rdc-win11) · [inglês](https://en.ittrip.xyz/windows/rdp/rdc-reinstall-win11)
- Internet Archive / Wayback Machine ([cópia arquivada de 2025](https://web.archive.org/web/20250319121744/https://go.microsoft.com/fwlink/?linkid=2247659) do fwlink antigo)

Se te ajudou, deixa uma ⭐ – ajuda quem está na mesma situação a encontrar rápido!
