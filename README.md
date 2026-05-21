# 👁️ Monitoramento das Aplicações

> **Resumo:** hoje a gente descobre os problemas pelos clientes. A proposta é descobrir antes, e já saber a causa.

---

## 😵 Como é hoje

```mermaid
flowchart TD
    A[👤 Cliente reclama de lentidão ou erro] --> B[Time começa a investigar]
    B --> C[Verifica logs manualmente]
    C --> D{Achei a causa?}
    D -->|❌ Não| E[Testa hipótese por hipótese]
    E --> F[🕐 Horas ou dias para resolver]
    D -->|✅ Sim| G[Corrige]

    style F fill:#e03131,color:#fff
    style G fill:#2f9e44,color:#fff
```

| ❌ Problema | 💥 Impacto |
|---|---|
| Só sabemos do erro quando o cliente reclama | Reputação prejudicada |
| Não sabemos se é o app, site, servidor ou banco | Investigação longa |
| Sem histórico, é difícil comparar antes e depois | Muda às cegas |
| Às vezes aumenta servidor sem saber se isso resolve | Custo jogado fora |

---

## 🎯 O Que Queremos

> **É como colocar câmeras e sensores em tudo — para enxergar em tempo real o que está acontecendo.**

```mermaid
flowchart LR
    A["😵 Hoje\nSabemos pelo cliente\nInvestigamos no escuro"] --> B["🔭 Com monitoramento\nVemos antes do cliente\nSabemos onde está o problema"]

    style A fill:#e03131,color:#fff
    style B fill:#2f9e44,color:#fff
```

### Antes vs. Depois

| | ❌ Sem monitoramento | ✅ Com monitoramento |
|---|---|---|
| **Como sabemos do problema** | Cliente reclama | Alerta automático |
| **Quanto tempo para entender** | Horas ou dias | Minutos |
| **O que sabemos** | "Deu erro" | "Tela X, versão 2.4, lento desde às 14h" |
| **Como agimos** | Tentativa e erro | Ação direcionada |

---

## 🗺️ O Que Vamos Monitorar

```mermaid
flowchart LR
    U[👤 Usuário] --> APP[📱 App / Site]
    APP --> SRV[🖥️ Servidores]
    SRV --> BD[(🗄️ Banco de Dados)]
    SRV --> CACHE[(⚡ Cache)]
    SRV --> BUSCA[(🔎 Busca)]

    APP --> OBS[📊 Central de\nMonitoramento]
    SRV --> OBS
    BD --> OBS
    CACHE --> OBS
    BUSCA --> OBS

    OBS --> DASH[🚨 Alertas &\nDashboards]

    style OBS fill:#1971c2,color:#fff
    style DASH fill:#f59f00,color:#fff
```

| Camada | O que monitoramos | Pergunta que responde |
|---|---|---|
| 📱 **App / Site** | Erros, telas lentas, versão com problema | Qual versão do app tá quebrando? Qual tela tá lenta? |
| 🖥️ **Servidores** | Velocidade, erros, disponibilidade | A API tá lenta? Caiu? Tem muito erro? |
| 🗄️ **Banco de dados** | Consultas lentas, sobrecarga | O banco tá travando as requisições? |
| ⚡ **Cache** | Uso de memória, eficiência | O cache tá funcionando? |
| 🔎 **Busca** | Desempenho de consultas | A busca tá pesada? |
| 🏗️ **Infraestrutura** | CPU, memória, disco dos servidores | O servidor tá no limite? |

---

## ❓ Perguntas Que Vamos Conseguir Responder

> Hoje nenhuma dessas perguntas tem resposta rápida. Com o monitoramento, todas têm.

| Pergunta | Hoje | Depois |
|---|:---:|:---:|
| O app está lento agora? | ❌ | ✅ |
| Qual versão do app está com mais erro? | ❌ | ✅ |
| O problema é no app ou no servidor? | ❌ | ✅ |
| O servidor está sobrecarregado? | ❌ | ✅ |
| O banco de dados está lento? | ❌ | ✅ |
| Um deploy recente piorou alguma coisa? | ❌ | ✅ |
| Quantos usuários foram afetados? | ❌ | ✅ |

---

## 🛠️ As Ferramentas (simplificado)

Não precisamos criar nada do zero — vamos usar ferramentas prontas que se conectam ao nosso sistema.

| Ferramenta | Para que serve | Analogia |
|---|---|---|
| 🔵 **New Relic** | Central de monitoramento dos servidores e app | Painel de controle do avião |
| 🔴 **Sentry** | Captura erros com detalhes (onde e por quê quebrou) | Câmera de segurança que grava o momento do erro |
| 🟠 **Firebase** | Mede a experiência real no app | Velocímetro do usuário |
| ☁️ **CloudWatch** | Monitora a infraestrutura AWS | Sensores do motor |

---

## 📅 Plano — 4 Semanas

```mermaid
flowchart LR
    S1["📦 Semana 1\nConectar tudo"] --> S2["📊 Semana 2\nPainéis & Alertas"]
    S2 --> S3["📱 Semana 3\nApp & Site"]
    S3 --> S4["🗄️ Semana 4\nBanco & Ajustes"]

    style S1 fill:#1971c2,color:#fff
    style S2 fill:#2f9e44,color:#fff
    style S3 fill:#e67700,color:#fff
    style S4 fill:#862e9c,color:#fff
```

| Semana | O que fazemos | O que ganhamos |
|:---:|---|---|
| **1** | Instalar ferramentas e conectar app ↔ servidor | Conseguimos rastrear um erro de ponta a ponta |
| **2** | Criar painéis e configurar alertas automáticos | Time é avisado antes do cliente reclamar |
| **3** | Monitorar app e site com detalhe de versão e tela | Sabemos qual versão está com problema |
| **4** | Monitorar banco, cache e ajustar custos | Visão completa de todo o sistema |

---

## 💰 Custo Mensal Estimado

| Opção | Para quem | Custo estimado |
|---|---|:---:|
| 🟢 **Início controlado** | Validar antes de escalar | **~US$ 100/mês** |
| 🔵 **Recomendado** | Time técnico usando no dia a dia | **~US$ 350/mês** |
| 🟣 **Escala total** | Crescimento do produto | **~US$ 700/mês** |

> 💡 A ideia é **começar pequeno** e só aumentar quando soubermos o que realmente precisamos.

---

## 🎯 Resultado Esperado

```mermaid
flowchart LR
    P["🔴 Antes\nEsperamos o cliente reclamar\nInvestigamos às cegas\nCorrigimos devagar"] --> R["🟢 Depois\nVemos o problema primeiro\nSabemos onde está\nCorrigimos rápido"]

    style P fill:#e03131,color:#fff
    style R fill:#2f9e44,color:#fff
```

> **Não é sobre mais tecnologia — é sobre enxergar o que já temos e agir com mais certeza.**
