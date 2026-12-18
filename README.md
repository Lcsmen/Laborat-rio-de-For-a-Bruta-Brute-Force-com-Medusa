# Laboratório de Força Bruta (Brute Force) com Medusa

Este repositório documenta um laboratório prático de ataque de força bruta utilizando a ferramenta **Medusa** em um ambiente controlado (ex.: Kali Linux + Metasploitable 2 / DVWA). O objetivo é compreender o funcionamento da ferramenta, o uso de *wordlists* e as principais medidas de defesa contra esse tipo de ataque.

> **Aviso Legal:** Todo o conteúdo aqui apresentado tem fins exclusivamente educacionais. A execução de testes de intrusão ou ataques de força bruta em sistemas sem autorização explícita é ilegal.

---

## 🎯 Objetivos do Laboratório

- Configurar um ambiente de testes isolado em rede local (máquinas virtuais).
- Utilizar *wordlists* personalizadas de usuários e senhas.
- Executar ataques de força bruta paralelizados com o **Medusa** contra serviços específicos (ex.: SSH, FTP, SMB).
- Documentar as evidências obtidas e propor medidas de mitigação.

---

## 📁 Estrutura do Repositório

- `wordlists/` — Listas de usuários (`users.txt`) e senhas (`passwords.txt`) utilizadas nos testes.
- `configs/` — Anotações de configuração do ambiente alvo (IP, serviços ativos, portas).
- `images/` — Capturas de tela documentando a execução e os resultados.

---

## 🛠️ Pré-requisitos

- **Sistema Operacional:** Kali Linux (ou outra distribuição Linux com o Medusa instalado)
- **Ferramenta:** Medusa (`medusa -h` para verificar a instalação)
- **Alvo:** Máquina virtual vulnerável em rede isolada (ex.: `192.168.56.101`)

---

## 🚀 Como Executar

### 1. Clonar o repositório
```bash
git clone [https://github.com/Lcsmen/Laborat-rio-de-For-a-Bruta-Brute-Force-com-Medusa.git](https://github.com/Lcsmen/Laborat-rio-de-For-a-Bruta-Brute-Force-com-Medusa.git)
cd SEU-REPOSITORIO
