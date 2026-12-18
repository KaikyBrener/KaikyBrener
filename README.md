<div align="center">

# Kaiky Brener

**Desenvolvedor · TI · Backend e integração de sistemas**

Vila Velha, ES · Análise e Desenvolvimento de Sistemas (UniSales)

</div>

---

## Sobre mim

Curso Análise e Desenvolvimento de Sistemas na UniSales e trabalho na área de TI, com suporte técnico, CFTV, controle de acesso e desenvolvimento. Boa parte dos meus projetos nasce de problemas reais desse dia a dia: converter gravações de DVR, comparar cadastros de controle de acesso, acompanhar equipamentos com defeito, integrar centrais de alarme.

**Foco atual:** C# e .NET, APIs, bancos de dados (PostgreSQL e MySQL), integração de sistemas e testes.

## Tecnologias

| | |
|---|---|
| **Linguagens** | C#, TypeScript, JavaScript, Python, C++, Java, SQL |
| **Backend** | ASP.NET Core, Entity Framework Core, Node.js (Express) |
| **Frontend** | React, Next.js, Vite, Tailwind CSS, Bootstrap, HTML, CSS |
| **Desktop e embarcados** | PySide6, PyInstaller, ESP32 com PlatformIO |
| **Banco de dados** | PostgreSQL (Supabase), MySQL, SQLite, Cloudflare D1 |
| **Infraestrutura e ferramentas** | Git, GitHub Actions, Docker, Cloudflare Workers, Render, Vercel |
| **Testes** | xUnit, pytest, Vitest, Playwright, `node:test` |

## Projetos em destaque

### [PHOENIX Converter — conversor de vídeo para Windows](https://github.com/KaikyBrener/phoenix-converter)
Aplicativo desktop que converte gravações de DVR (`.dav`) em MP4 sem recodificar o vídeo sempre que possível, com fila de conversões, aceleração por GPU, histórico em SQLite e instalador próprio. Tem CI com build completo no Windows, autoteste do executável e versões publicadas em Releases.
`Python` · `PySide6` · `FFmpeg` · `SQLite` · `PyInstaller` · `Inno Setup` · `pytest`

### [CentralHub — integração de centrais de alarme](https://github.com/KaikyBrener/centralhub)
Sistema para operar centrais de alarme de fabricantes diferentes numa única interface. Implementa o protocolo de monitoramento da JFL (eventos Contact ID, zonas, partições, PGM) e parte do ISECNet da Intelbras, com um SDK de adaptadores por fabricante e 106 testes.
`C#` · `ASP.NET Core` · `EF Core` · `SQLite` · `React` · `TypeScript`

### [ConectJovem — gestão de ministério jovem](https://github.com/KaikyBrener/Conecta-Jovem)
Sistema web mobile-first para jovens, grupos, encontros, chamada, alertas de faltas e tarefas de acompanhamento. As regras de acesso ficam no Postgres (Row Level Security), com testes de banco, E2E e de concorrência. Publicado em [conectjovem.com.br](https://conectjovem.com.br).
`React` · `TypeScript` · `Supabase` · `PostgreSQL` · `Tailwind CSS` · `Vitest` · `Playwright`

### [BioControl — controle de presença por biometria](https://github.com/KaikyBrener/BioControl)
Leitor de digital com ESP32 que funciona sem internet: a placa cria a própria rede Wi-Fi e serve um painel web para cadastrar digitais, registrar entrada e saída e exportar o histórico. Firmware em módulos, com máquina de estados para o cadastro e API REST. Projeto em grupo do Projeto Integrador da UniSales.
`ESP32` · `C++` · `PlatformIO` · `LittleFS` · `JavaScript`

### [Checklist de baias — controle de equipamentos](https://github.com/KaikyBrener/ChecklistBaias)
Checklist por troca de turno para as baias de uma central de monitoramento: cada defeito vira uma ocorrência com histórico até o conserto, e o painel mostra tempo de reparo e equipamentos reincidentes. Perfis de acesso, CSV e implantação com Docker.
`TypeScript` · `Node.js` · `Express` · `SQLite` · `React` · `Docker`

### [Comparador de nomes — Control iD](https://github.com/KaikyBrener/ComparadorDeNomes)
Compara a lista de nomes do sistema com a do dispositivo de controle de acesso e aponta quem deve ser removido, separando os nomes parecidos para revisão manual.
`C#` · `ASP.NET Core` · `TypeScript` · `Vite` · `Docker`

### [Prova-On — provas online](https://github.com/KaikyBrener/Provan-On)
Sistema de provas online: o professor cria a prova e compartilha um código; o aluno responde sem precisar de conta e vê a nota após o encerramento.
`C#` · `ASP.NET Core` · `EF Core` · `Next.js` · `TypeScript`

### [PHOENIX V5 — imagens e Base64 no navegador](https://github.com/KaikyBrener/phoenix-64)
Ferramenta web de uso diário: converte imagem em Base64 e vice-versa, comprime para até 200 KB e guarda o histórico localmente, sem enviar nada a servidor.
`HTML` · `CSS` · `JavaScript`

### [Kaiky Assistant — assistente no Discord](https://github.com/KaikyBrener/Kaiky-Assistent)
Bot de tarefas, lembretes e registro de bugs no plano gratuito do Cloudflare Workers, usando Interactions HTTP em vez de conexão permanente, com D1 e Cron.
`JavaScript` · `Cloudflare Workers` · `D1` · `Discord API`

Veja todos os projetos em [meus repositórios](https://github.com/KaikyBrener?tab=repositories).
