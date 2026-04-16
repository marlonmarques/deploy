# ⚙️ SaaS Deploy Pipeline — CI/CD com Docker, GitHub Actions e Webhook Self-Hosted

Este repositório documenta a estratégia de deploy utilizada em ambientes SaaS em produção, com foco em **eficiência, previsibilidade e redução de custo de infraestrutura**.

A arquitetura foi projetada para eliminar o trabalho pesado do servidor de produção, utilizando **imagens imutáveis e automação completa de pipeline**.

---

## 🎯 Problema

Em muitos sistemas:

* o servidor de produção realiza build
* deploys são lentos e inconsistentes
* alto consumo de CPU/memória durante releases
* dificuldade de rollback

---

## 🚀 Solução

Foi implementada uma pipeline onde:

* o build é feito fora do servidor
* as imagens são versionadas
* o deploy é automatizado
* o servidor apenas executa

---

## 🔁 Fluxo de Deploy

```text
git push
   ↓
GitHub Actions (build + testes)
   ↓
Docker Hub (imagens versionadas)
   ↓
Webhook
   ↓
Servidor (aaPanel / Docker Compose)
   ↓
Pull + Restart dos containers
```

---

## ⚙️ Estratégia

### ✔️ Build Externo

* Executado via GitHub Actions
* Geração de imagem Docker
* Execução de testes automatizados

---

### ✔️ Imagens Imutáveis

* Versionamento no Docker Hub
* Facilita rollback
* Evita inconsistência de ambiente

---

### ✔️ Deploy via Webhook

* Disparo automático após build
* Atualização sem intervenção manual

---

### ✔️ Servidor leve

O servidor de produção:

* não realiza build
* apenas executa:

  * `docker compose pull`
  * `docker compose up -d`
  * limpeza de imagens
  * reload de serviços

---

## 🧠 Script de Deploy (exemplo)

```bash
docker compose pull app worker scheduler
docker compose up -d --remove-orphans
docker image prune -f
php artisan optimize:clear
php artisan octane:reload
```

---

## 🏗️ Arquitetura de Execução

* App container (API)
* Worker (filas)
* Scheduler (jobs)
* Redis (cache/queue)
* Banco isolado

---

## 📦 Tecnologias

* GitHub Actions
* Docker / Docker Compose
* Docker Hub
* Webhook
* Laravel Octane
* Redis

---

## 🎯 Benefícios

* Deploy mais rápido e previsível
* Redução de carga no servidor
* Facilidade de rollback
* Melhor organização da infraestrutura
* Escalabilidade operacional

---

## 🧠 Observação

Este repositório representa a estratégia de deploy aplicada em sistemas SaaS reais em produção.

---

## 👨‍💻 Autor

Marlon Cândido Marques
Software Engineer • Tech Lead • Arquitetura SaaS

🔗 https://github.com/marlonmarques
