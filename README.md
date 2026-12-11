# Grupo Phoenix DEV

## Projeto Integrado — VÉST Moda Contemporânea

A VÉST é uma proposta de loja de moda contemporânea, com roupas e acessórios, acompanhada de uma landing page institucional e de um sistema administrativo para gerenciamento de produtos, clientes e pedidos.

## Sobre o projeto

O **VÉST — Moda Contemporânea** é um projeto integrador desenvolvido pela equipe Phoenix DEV, durante o curso de Desenvolvimento de Sistemas do SENAI Jandira. O projeto tem como objetivo desenvolver uma solução tecnológica para auxiliar na administração de uma loja de roupas e acessórios, reunindo funcionalidades que facilitam o gerenciamento de clientes, produtos, pedidos e informações da empresa.

Durante o desenvolvimento, trabalhamos com diferentes áreas da tecnologia, colocando em prática os conhecimentos adquiridos ao longo do curso. O projeto envolveu desde o planejamento e levantamento de requisitos até a programação do sistema, criação da interface visual, preparação dos computadores e implementação dos serviços de rede.

## O que desenvolvemos e aprendemos

Ao longo do projeto, tivemos a oportunidade de aprofundar nossos conhecimentos em diferentes tecnologias e conceitos da área de Desenvolvimento de Sistemas.

- **Lógica de Programação:** aplicamos conceitos de programação utilizando Python, trabalhando com estruturas condicionais, repetições, funções, organização do código e desenvolvimento das funcionalidades do sistema.
- **Banco de Dados:** utilizamos SQLite para armazenar e organizar as informações do sistema, trabalhando com tabelas e operações de cadastro, consulta, atualização e exclusão de dados.
- **Desenvolvimento Web:** trabalhamos com HTML e CSS para construir a interface visual da página inicial, aplicando conceitos de estruturação, estilização e organização de elementos.
- **Redes de Computadores:** estudamos a comunicação entre computadores, configuração de serviços de rede e utilização de ferramentas como Docker para estruturar o ambiente de funcionamento dos serviços.
- **Sistemas Operacionais:** tivemos contato prático com a preparação dos sistemas Windows 10 e Debian Linux em computadores destinados às funções de cliente e servidor.

Além dos conhecimentos técnicos, o desenvolvimento também proporcionou experiência com organização de tarefas, divisão de responsabilidades, pesquisa de soluções, resolução de problemas e trabalho em equipe.

## Considerações finais

O desenvolvimento do VÉST permitiu integrar diferentes conhecimentos em um único projeto, aproximando o aprendizado em sala de aula de situações práticas encontradas no desenvolvimento de soluções tecnológicas.

Mais do que construir um sistema de gestão, o projeto foi uma oportunidade de experimentar tecnologias, compreender como diferentes áreas da informática se relacionam e desenvolver habilidades importantes para nossa formação profissional.

---

# INTEGRANTES E CONTRIBUIÇÕES

## [Isabela Nogueira](https://github.com/isabella2620)

- **LIMA — Linguagem de Marcação:** desenvolvimento da Landing Page em HTML e CSS em conjunto com Gabriel Moreira.
- **SOP — Sistemas Operacionais:** preparação do computador cliente com Windows 10 e Linux Debian.
- **ARI — Arquitetura de Redes:** participação na execução dos comandos e procedimentos de configuração da rede, seguindo as orientações e pesquisas realizadas por André.
- **Apoio ao projeto:** revisão dos documentos e disponibilização/hospedagem das máquinas virtuais utilizadas na atividade de infraestrutura.

## [André Bispo](https://github.com/Bispokkjsz)

- **LOPAL — Lógica de Programação:** desenvolvimento do sistema administrativo em Python, utilizando Streamlit e SQLite.
- **LER — Levantamento de Requisitos:** elaboração e documentação dos requisitos do sistema Python e da landing page, em conjunto com Gabriel Moreira.
- **ARI — Arquitetura de Redes:** pesquisa dos comandos e procedimentos necessários para configurar a infraestrutura; orientação dos demais integrantes durante a execução.
- **SOP — Sistemas Operacionais:** participação na preparação do Linux Debian na máquina utilizada como servidor.

## [Gabriel Moreira](https://github.com/gabrielmpc-lab)

- **LIMA — Linguagem de Marcação:** desenvolvimento da Landing Page em HTML e CSS em conjunto com Isabela Nogueira.
- **LER — Levantamento de Requisitos:** elaboração e documentação dos requisitos do projeto em conjunto com André Bispo.
- **ARI — Arquitetura de Redes:** participação na execução dos comandos e procedimentos de configuração da rede, seguindo as orientações e pesquisas realizadas por André.
- **SOP — Sistemas Operacionais:** participação na preparação do Linux Debian na máquina utilizada como servidor.
- **Organização do projeto:** criação e compartilhamento do repositório GitHub e organização dos documentos do projeto.

---

# ETAPAS E ENTREGÁVEIS POR MATÉRIA

## LOPAL — Lógica de Programação

Desenvolvimento do sistema administrativo da VÉST utilizando Python, Streamlit e SQLite. O sistema permite consultar e gerenciar produtos, consultar clientes, registrar pedidos e acompanhar seus status.

### Estrutura do projeto

```text
vest/
├── .streamlit/
│   └── config.toml
├── app.py
├── banco.py
├── login.py
├── home.py
├── produtos.py
├── cadastro.py
├── clientes.py
├── pedidos.py
└── vest.db
```

### Materiais

- **Código-fonte do sistema:** [Acessar a pasta vest no GitHub](https://github.com/gabrielmpc-lab/projeto-integrado/tree/main/vest)
- **Repositório principal:** [Projeto Integrado — V'ÉST](https://github.com/gabrielmpc-lab/projeto-integrado)

**Responsável principal:** André Bispo.

## LER — Levantamento de Requisitos

Documentação da visão, escopo, regras de negócio e requisitos funcionais e não funcionais da solução. A elaboração dos requisitos foi realizada por André Bispo e Gabriel Moreira.

### Materiais

- [Escopo do Projeto — Google Docs](https://docs.google.com/document/d/1HNGfTpRYYqhmliKOOpthIWnQM_46Lu-SLQdxniCVTw0/edit?tab=t.0)
- [Detalhamento do Projeto — Google Docs](https://docs.google.com/document/d/19rER9C9J4B-nWiHSsb_wBySPhuPjSt_xBUvMN-2w_FA/edit?tab=t.0)
- [Regras de Negócio (PDF)](https://github.com/user-attachments/files/35639445/VEST_RN_Regras_Negocio.pdf)
- [Requisitos Não Funcionais (PDF)](https://github.com/user-attachments/files/35639432/VEST_RNF_Requisitos_nao_funcionais.pdf)
- [Requisitos Funcionais (PDF)](https://github.com/user-attachments/files/35639404/VEST_Requisito_funcional.pdf)

**Responsáveis:** André Bispo e Gabriel Moreira.

## ARI — Arquitetura de Redes

Configuração da infraestrutura de rede para permitir a comunicação entre as máquinas cliente e servidor e disponibilizar os serviços do projeto.

André pesquisou os comandos e procedimentos necessários e orientou a equipe. Gabriel e Isabela participaram principalmente da execução dos comandos e das configurações, com a colaboração dos três integrantes.

A infraestrutura documentada utiliza serviços em contêineres, incluindo DNS, servidor Web para a Landing Page e ambiente Python/Streamlit para o sistema administrativo.

### Materiais

- [Documentação dos comandos utilizados no Terminal (PDF)](https://github.com/user-attachments/files/35828395/Documentacao_Terminal_Vest.pdf)
- [Prints da Configuração da Rede (PDF)](https://github.com/user-attachments/files/35828526/Prints.da.Configuracao.da.Rede.pdf)
- [Repositório da infraestrutura de rede](https://github.com/gabrielmpc-lab/rede-da-vest)
- [Arquivo docker-compose.yml](https://github.com/gabrielmpc-lab/rede-da-vest/blob/main/docker-compose.yml)
- [Configuração do DNS — Corefile](https://github.com/gabrielmpc-lab/rede-da-vest/blob/main/dns/Corefile)
- [Dockerfile da aplicação](https://github.com/gabrielmpc-lab/rede-da-vest/blob/main/app/Dockerfile)

**Participação:** André Bispo, Gabriel Moreira e Isabela Nogueira.

## SOP — Sistemas Operacionais

Preparação dos sistemas operacionais utilizados nos computadores cliente e servidor, como etapa de apoio à infraestrutura de rede.

No computador cliente, foram preparados o Windows 10 e o Linux Debian, com 50 GB destinados ao Linux. O processo de instalação/configuração do Windows foi deixado para prosseguir automaticamente.

No computador servidor, foi preparado somente o Linux Debian, também deixado para prosseguir automaticamente.

Isabela realizou a preparação dos sistemas no computador cliente. André e Gabriel também participaram da preparação do Debian na máquina utilizada como servidor.

Esta etapa teve caráter complementar: o foco principal do trabalho de infraestrutura foi a configuração da rede, documentada em ARI.

### Material

- [Relatório de Sistemas Operacionais — SOP (DOCX)](https://github.com/user-attachments/files/36238599/Relatorio_SOP_VEST.pdf)


**Participação:** Isabela Nogueira, André Bispo e Gabriel Moreira.

## LIMA — Linguagem de Marcação

Criação da Landing Page institucional da VÉST utilizando HTML e CSS, com apresentação da marca, informações sobre a loja e seus serviços.

O desenvolvimento foi realizado por Gabriel Moreira e Isabela Nogueira.

### Materiais

- [Protótipo da Landing Page — Figma](https://www.figma.com/design/CxR5RfxuQQhKyliPZECAvf/Projeto-Integrado?node-id=0-1&p=f&t=H5a58v1SBmubwNA7-0)
- [Wireframe da Landing Page (PDF)](https://github.com/user-attachments/files/35107167/Landing.pages.-.Wireframe.pdf)
- [Landing Page publicada — GitHub Pages](https://gabrielmpc-lab.github.io/projeto-integrado/)
- [Código HTML — index.html](https://github.com/gabrielmpc-lab/projeto-integrado/blob/main/index.html)
- [Arquivos do projeto e estilos CSS](https://github.com/gabrielmpc-lab/projeto-integrado/tree/main)

**Responsáveis:** Gabriel Moreira e Isabela Nogueira.

---

# REPOSITÓRIOS DO PROJETO

- [Repositório principal — Projeto Integrado VÉST](https://github.com/gabrielmpc-lab/projeto-integrado)
- [Repositório da infraestrutura de rede](https://github.com/gabrielmpc-lab/rede-da-vest)

---

# OBSERVAÇÕES

- Os documentos e materiais originais foram mantidos sem alteração; este README apenas organiza e referencia os entregáveis.
- O relatório de SOP foi elaborado separadamente a partir das informações fornecidas pela equipe.
- Para que o link do relatório SOP funcione no GitHub, mantenha o arquivo `Relatorio_SOP_VEST.docx` dentro da pasta `docs` do repositório, conforme o caminho indicado acima.
