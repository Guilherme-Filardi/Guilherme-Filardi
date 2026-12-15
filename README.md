<p align="center">
  <img src="assets/capa.svg" width="100%" alt="Guilherme Filardi, Engenheiro Eletricista e Analista de Projetos I. Ao fundo, uma curva medida em bancada: com o mesmo comando, a potência do motor cai de 869 W para 654 W em 77 segundos.">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/guilhermefilardifeis"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:guifilardi@gmail.com"><img src="https://img.shields.io/badge/E--mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>
</p>

Sou engenheiro eletricista formado pela UNESP e Analista de Projetos I na Engenharia Industrial da **Eldorado Brasil**, no planejamento e controle de projetos de CAPEX. No caminho, acabo escrevendo bastante software. Gosto de problema que dá para medir: o número antes, o número depois e o motivo da diferença.

A curva aí de cima é um deles: a bateria do meu trabalho de graduação descarregando em bancada, com o mesmo comando e cada vez menos potência. [O projeto](https://github.com/Guilherme-Filardi/controle-potencia-aerodesign) é o controle que corrige isso.

## Projetos

### [fuzz player](https://github.com/Guilherme-Filardi/fuzz-player)

Um tocador de música para Windows e Android, para quem ainda tem os próprios arquivos. Sem internet, sem conta e sem anúncio. Disco sem capa ganha um desenho feito pelo próprio som, e o computador e o celular conversam pela rede de casa.

<p align="center">
  <img src="assets/fuzz-tocando.jpg" width="26%" alt="Tela do fuzz tocando uma música, com a capa desenhada pelo som">
  <img src="assets/fuzz-discos.jpg" width="26%" alt="Tela do fuzz com a grade de discos, cada um com o seu desenho">
  <img src="assets/fuzz-onda.jpg" width="26%" alt="Tela do fuzz com a forma de onda da música">
</p>

Flutter, 238 testes automatizados. **[Baixar para Windows](https://github.com/Guilherme-Filardi/fuzz-player/raw/main/download/fuzz-setup.exe)**. No Android, em teste na Google Play.

### [Controle de potência para AeroDesign](https://github.com/Guilherme-Filardi/controle-potencia-aerodesign)

Meu trabalho de graduação. Um ESP32 entre o receptor e o ESC mantém a mesma potência para a mesma posição do manche, mesmo com a bateria descarregando. PID com ação antecipatória, modelo do motor levantado em bancada e placa feita em casa.

Na missão simulada, a potência em cada posição do manche variou no máximo **0,2%**. Sem o sistema, a queda é de 16% a 20%. O modelo do motor erra 18,9 W em dados que não entraram no ajuste; o modelo linear usual erra 41,0 W.

### PAPEL

Plataforma web interna de planejamento de projetos industriais na Eldorado Brasil, com mais de 50 projetos por ano e mais de 2.000 testes automatizados. Python, PostgreSQL, API própria e tela em React. A arquitetura passou por safety assessment para não perder dado nem ficar fora do ar.

### E mais

- **[Análise Ethereum](https://github.com/Guilherme-Filardi/analise-ethereum)**: estudo do ETH com dado público, de 2017 a 2026, com previsão diária conferida no dia seguinte. A faixa de 80% acertou 80,3% dos dias; a direção acertou 51,7%, que é cara ou coroa. Python, FastAPI e React.
- **Meu Golf**: aplicativo Android que conversa com o meu carro pela porta OBD-II, com mostradores ao vivo, leitura de falhas e o caderno de manutenção. São 91 sensores e 9 centrais, em teste no carro. Flutter.
- **Extrator de eventos corporativos**: lê avisos aos acionistas em PDF com o Claude e devolve 23 campos, cada um com o trecho do PDF que o prova. São 8 documentos e 184 campos, com gabarito para medir o acerto.
- **Bancada pino sobre disco**: instrumentação de baixo custo para ensaio de atrito, montada por R$ 600. Artigo aceito na revista RECRIAI em 2026.

## De onde eu venho

- **Zebra Aerodesign**, mais de 5 anos: Gerente de Projetos Elétricos e Safety Assessment e, antes, Gerente de Telemetria e Sistemas Embarcados.
- **UNESP Ilha Solteira**: reconhecimento de mérito como melhor aluno da turma e bolsa de iniciação científica do CNPq.

## O que sei fazer

- **Elétrica e eletrônica**: projeto elétrico, eletrônica analógica e digital, processamento de sinais, máquinas e acionamentos.
- **Controle e embarcados**: PID com ação antecipatória, instrumentação, telemetria e aquisição de dados, protocolos I2C, MQTT, SBUS e S.Port.
- **Confiabilidade**: safety assessment e safety case, FMEA, FTA, modelagem de ameaças e análise de impacto no negócio (RTO e RPO), tanto em avião de competição (SAE ARP4761) quanto em software e dado corporativo.
- **Software**: Clean Architecture e DDD, API, testes automatizados, análise de dados e estatística.
- **Gestão**: projetos de CAPEX, controle físico-financeiro e liderança técnica de equipe.
- **Inglês fluente.**

## Ferramentas

**Embarcados e hardware**<br>
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square)
![Simulink](https://img.shields.io/badge/Simulink-0076A8?style=flat-square)

**Software e dados**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Excel VBA](https://img.shields.io/badge/Excel%20VBA-217346?style=flat-square&logo=microsoftexcel&logoColor=white)

---

<p align="center">
  <i>"Regret is proof you've grown. The fact that you wish you had done better<br>
  means you are already someone who would."</i><br>
  <sub>Grovyle, em Pokémon Mystery Dungeon: Explorers of Sky</sub>
</p>

<br>

> *I am not a good man*  
> *and maybe i'll never be*  
>   
> *but the sky knows*  
> *that i try my harder*  
> *to be better in every way.*  
>   
> *that despite my sins*  
> *and my lowest ways*  
>   
> *i try to be a better man*  
> *than the one i was yesterday.*  
>  
> `@}-,-'--`
