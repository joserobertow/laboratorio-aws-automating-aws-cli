# Laboratório AWS — Automatizando Serviços com Scripting e AWS CLI

Projeto de aprendizado prático sobre **automação de tarefas na AWS** usando três formas de acesso: **Console de Gerenciamento**, **AWS CLI** e **AWS SDK (Python/boto3)**. O laboratório também usa **AWS Systems Manager Session Manager** para acesso seguro à instância EC2, executa operações no **Amazon S3**, cria e rotaciona snapshots do **Amazon EBS**, controla instâncias EC2 por tags ("Stopinator") e publica métricas personalizadas no **Amazon CloudWatch**.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, chave privada, ID de conta ou dado sensível é publicado aqui.

## Objetivos

- Conectar a uma instância EC2 Linux pelo **Session Manager** (sem expor SSH).
- Comparar o mesmo tipo de operação feita pelo Console, pela AWS CLI e por script (SDK).
- Usar a AWS CLI para criar bucket S3, copiar/sincronizar arquivos e listar conteúdo.
- Criar snapshots EBS manualmente, pela CLI e por script com rotação (retenção).
- Automatizar parada/término de instâncias EC2 com base em tags (script "Stopinator").
- Publicar métricas personalizadas no CloudWatch via CLI.
- Entender como credenciais são obtidas pela instância (Instance Metadata / IAM Role) e boas práticas de segurança.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **AWS Systems Manager Session Manager** | Acesso seguro à instância sem abrir porta SSH |
| **AWS CLI** | Comandos para EC2, S3, EBS snapshots e CloudWatch |
| **AWS SDK (boto3/Python)** | Automação programática com lógica (limpeza, rotação, controle por tag) |
| **Amazon S3** | Criação de bucket, `cp`, `ls`, `sync` para backup/sincronização |
| **Amazon EBS snapshots** | Backup incremental, criação por console/CLI/script e rotação |
| **Tag-based automation** | Script que age apenas em recursos com tag específica |
| **Amazon CloudWatch** | Métricas personalizadas (`put-metric-data`) e visualização |
| **IAM Role / Instance Metadata** | Credenciais temporárias para scripts/CLI na instância |

## Cenário

Em vez de executar tarefas repetitivas manualmente no console, a equipe de nuvem automatiza rotinas comuns: criação de recursos, backup de volumes, sincronização de arquivos para o S3, desligamento de instâncias fora de uso e envio de métricas de aplicação. A automação reduz erro humano, padroniza operações e ajuda no controle de custos.

## Arquitetura

![Arquitetura da automação com Session Manager, CLI/SDK e serviços AWS](images/arquitetura-automating-aws-cli.svg)

Fluxo resumido:

- O operador acessa a **instância EC2** pelo **Session Manager** (IAM + HTTPS), sem chave SSH exposta.
- Na instância, scripts/CLI usam credenciais temporárias da **IAM Role** (Instance Metadata) para chamar APIs da AWS.
- A **AWS CLI/SDK** gerencia recursos: pares de chaves EC2, buckets/objetos no **S3**, snapshots de volumes **EBS**, tags/estado de instâncias EC2 e métricas no **CloudWatch**.

## Pré-requisitos

- Conta AWS com permissões para EC2, S3, EBS, CloudWatch, SSM e IAM.
- Instância EC2 com SSM Agent e role IAM anexada (permissões mínimas necessárias).
- AWS CLI e Python/boto3 disponíveis no ambiente de execução.

> Em laboratório guiado, a instância e a role podem vir prontas. Em conta própria, evite salvar chaves privadas na instância e aplique menor privilégio.

## Passo a passo (resumo da prática)

### 1) Acesso seguro com Session Manager

1. Abrir a sessão da instância EC2 pelo **AWS Systems Manager Session Manager**.
2. Confirmar que o terminal está no diretório do usuário (`/home/ec2-user`).

Vantagem: acesso administrativo sem abrir porta 22 para a internet.

### 2) Três formas de fazer a mesma operação (EC2 key pair)

1. **Console:** criar um key pair no EC2 e observar o download da chave.
2. **AWS CLI:** criar via `aws ec2 create-key-pair ...`.
3. **SDK (Python):** executar script que chama a API do EC2 via boto3.
4. Validar no console que os pares foram criados.
5. Rodar script de limpeza para remover os pares de teste.

Isso mostra equivalência entre interfaces: visual, linha de comando e programática.

### 3) Automação com Amazon S3 (CLI)

1. Criar bucket (nome globalmente único):

```bash
aws s3 mb s3://data-<numero>
```

2. Copiar um arquivo:

```bash
aws s3 cp arquivo.py s3://data-<numero>
```

3. Listar conteúdo:

```bash
aws s3 ls s3://data-<numero>
```

4. Sincronizar diretório local com o bucket:

```bash
aws s3 sync . s3://data-<numero>
```

O `sync` envia apenas arquivos novos/alterados, útil para backups incrementais.

### 4) Snapshots EBS (console, CLI e script com rotação)

1. **Console:** criar snapshot manual de um volume EBS.
2. **CLI:** criar snapshot informando o `volume-id`:

```bash
aws ec2 create-snapshot --description "CLI" --volume-id <VOLUME_ID>
```

3. **Script (snapshotter):** para cada volume, criar snapshot novo e remover os mais antigos, mantendo apenas os N mais recentes.
4. Executar o script mais de uma vez e confirmar a rotação.

Snapshots são incrementais; a rotação evita acúmulo desnecessário.

### 5) Controle de instâncias por tag ("Stopinator")

1. Revisar script que lista instâncias e atua só nas que têm a tag `stopinator`.
2. Executar sem tag: nenhuma instância é afetada (proteção contra ação acidental).
3. Adicionar tag `stopinator=stop` na instância de teste e executar: instância é interrompida.
4. Alterar para `stopinator=terminate` e executar: instância é terminada.

Padrão útil: automação orientada por tags para ligar/desligar ambientes fora do horário.

### 6) Métricas personalizadas no CloudWatch

1. Publicar métrica via CLI:

```bash
aws cloudwatch put-metric-data --namespace Lab --metric-name <SUAS_INICIAIS> --value 42
```

2. No console do CloudWatch, localizar o namespace/métrica e visualizar o ponto.
3. Gerar mais pontos (ex.: script interativo) e observar agregações por período.

Métricas personalizadas permitem monitorar sinais de negócio/aplicação além das métricas padrão.

### 7) Segurança de credenciais

- Na instância EC2 com IAM Role, a CLI/SDK obtém credenciais temporárias pelo **Instance Metadata Service**.
- No computador local, usar perfis/configuração segura (nunca hardcode de chaves no código).
- Preferir credenciais temporárias, MFA e menor privilégio.

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Session Manager | Sessão aberta na EC2 sem SSH público |
| Key pair (console/CLI/SDK) | Pares criados e depois removidos pelo script de limpeza |
| S3 | Bucket criado; arquivo copiado; `sync` replica arquivos novos/alterados |
| Snapshots EBS | Snapshots criados por console/CLI/script; rotação mantém os mais recentes |
| Stopinator | Só age em instâncias com tag `stopinator`; stop/terminate conforme valor |
| CloudWatch | Métrica personalizada visível no namespace configurado |
| Credenciais | CLI/SDK funcionam via role da instância (sem chave fixa no script) |

## Boas práticas

- Não armazenar chaves privadas/segredos em instâncias, repositórios ou logs.
- Usar IAM Role com permissões mínimas para automação.
- Preferir Session Manager em vez de abrir SSH (porta 22) para a internet.
- Marcar recursos com tags para governança e automação segura.
- Testar scripts em ambiente não produtivo e usar modo "dry-run" quando disponível.
- Rotacionar snapshots/backups e definir retenção.
- Agendar tarefas (cron/EventBridge/SSM Automation) com monitoramento e alertas.

## Limpeza

1. Excluir objetos e o bucket S3 de teste.
2. Remover snapshots de laboratório desnecessários.
3. Excluir key pairs criados para teste.
4. Encerrar instâncias de teste e remover tags temporárias.
5. Apagar métricas/logs de teste se aplicável e revisar custos.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-automating-aws-cli.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referências conceituais consultadas: documentação oficial da AWS (AWS CLI, Systems Manager Session Manager, Amazon S3, Amazon EBS, Amazon EC2, Amazon CloudWatch e IAM), disponível em https://docs.aws.amazon.com/.

---

**Data da atividade:** 23 de outubro de 2026.
