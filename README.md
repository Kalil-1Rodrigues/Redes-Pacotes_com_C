# "Laboratório de C Baixo Nível e Segurança Ofensiva"

> *"You don't learn C because it's convenient. You learn C because it's the language the machine actually speaks."*

Este repositório documenta minha prática de aprendizado em **Linguagem C**, **Programação de Sistemas** e **Segurança Ofensiva**. O objetivo deste laboratório é sair da camada de abstração de linguagens de alto nível e entender como o sistema operacional, a rede e a memória funcionam por baixo dos panos — desmistificando ferramentas como **Nmap**, **Netcat** e **Volatility**.

(Algumas partes do "README" foi gerado por IA, como RoadMap de Projeto, estrutura de pastas que eu espero que fique e o "COMO EXECUTAR").
---

## Roadmap de Projeto

O desenvolvimento está dividido em três etapas práticas e progressivas:

- [ ] **01. Cliente e Servidor de Chat TCP (`01-tcp-chat/`)**
  - **Foco:** Programação de redes em baixo nível utilizando diretamente a API de *Sockets* do sistema operacional (`socket`, `bind`, `listen`, `accept`, `connect`, `send`, `recv`).
  - **Objetivo:** Compreender o fluxo bruto de bytes na camada de transporte, manipulação de *File Descriptors*, `structs` de rede (`sockaddr_in`) e o funcionamento interno de ferramentas de comunicação e varredura.

- [ ] **02. Scanner de Memória de Processos (`02-memory-scanner/`)**
  - **Foco:** Arquitetura de memória virtual, *Endianness* e leitura de espaço de endereçamento de processos em execução (via `/proc/[pid]/mem` ou `ptrace` no Linux / Win32 API no Windows).
  - **Objetivo:** Entender como variáveis e estruturas de dados residem fisicamente na RAM, replicando a lógica fundamental de ferramentas de forense computacional e *debuggers*.

- [ ] **03. Buffer Overflow em Laboratório (`03-buffer-overflow-lab/`)**
  - **Foco:** Anatomia da *Stack* (pilha de execução), *Stack Frames*, registradores e gerenciamento manual de buffers.
  - **Objetivo:** Analisar o comportamento de programas C intencionalmente vulneráveis em ambiente isolado, observando na prática como o estouro de buffer sobrescreve o endereço de retorno (*Return Address*) e altera o fluxo de execução.

---

## Estrutura do Repositório (que eu espero que fique)

```text
c-offensive-security-lab/
├── 01-tcp-chat/
│   ├── src/
│   │   ├── server.c
│   │   └── client.c
│   ├── Makefile
│   └── README.md
├── 02-memory-scanner/
│   ├── src/
│   │   ├── scanner.c
│   │   └── target_dummy.c
│   ├── Makefile
│   └── README.md
├── 03-buffer-overflow-lab/
│   ├── src/
│   │   ├── vuln.c
│   │   └── exploit.py
│   └── README.md
├── docs/
│   └── anotacoes-estudo.md
├── .gitignore
└── README.md
```

---

##  Como Compilar e Executar (ABSTRATO!)

Os códigos são desenvolvidos prioritariamente para ambiente **Linux** utilizando o compilador **GCC**.

### Compilação padrão (Projetos 01 e 02)
```bash
gcc -Wall -Wextra -o server 01-tcp-chat/src/server.c
gcc -Wall -Wextra -o client 01-tcp-chat/src/client.c
```

### Compilação de laboratório sem proteções (Apenas Projeto 03)
Para fins estritamente educacionais de visualização da pilha sem mitigações modernas do compilador:
```bash
gcc -fno-stack-protector -z execstack -no-pie -o vuln 03-buffer-overflow-lab/src/vuln.c
```

---

##  Referências de Estudo

- **Livros:**
  - *Ainda nenhum
  - 
- **Canais & Materiais:**
  - Jacob Sorber (Systems Programming & Sockets in C)
  - Papo Binário / Fernando Mercês (Engenharia Reversa e C)
  - Fabio Akita 

---

##  Aviso Legal (Disclaimer)

Todo o conteúdo, código-fonte e anotações presentes neste repositório têm **finalidade exclusivamente educacional e de pesquisa em segurança defensiva/ofensiva**. Os testes de exploração de memória são realizados estritamente em binários próprios e ambientes virtuais isolados.
