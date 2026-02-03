---
description: Sincroniza reuniões do Granola para o Obsidian Vault
arguments:
  - name: days
    description: Número de dias para buscar (padrão: 7)
    required: false
    default: "7"
---

# Sincronizar Reuniões do Granola para Obsidian

Sincronize as reuniões dos últimos $ARGUMENTS dias (padrão: 7) do Granola para o Obsidian Vault.

## Instruções

1. **Buscar reuniões:**
   - Use `granola-mcp:list_meetings` com `from_date: "$ARGUMENTSd"` e `limit: 50`

2. **Para cada reunião encontrada:**

   a. **Verificar se já existe no Obsidian:**
      - Caminho: `[INSIRA AQUI O CAMINHO DA PASTA QUE QUER SALVAR SEUS ARQUIVOS]`
      - Nome: `YYYY-MM-DD-titulo-da-reuniao.md` (kebab-case, sem acentos)
      - Verificar pelo `granola_id` no frontmatter para evitar duplicatas
      - Se existir, pular para próxima reunião

   b. **Buscar detalhes completos:**
      - `granola-mcp:get_meeting` para metadados
      - `granola-mcp:get_meeting_notes` para resumo
      - `granola-mcp:get_transcript` (se `has_transcript: true`)

   c. **Criar arquivo .md:**

```markdown
---
date: YYYY-MM-DD
created: YYYY-MM-DDTHH:MM
time: HH:MM
title: "Nome da Reunião"
type: meeting
source: granola
granola_id: "uuid-da-reuniao"
participants:
  - Participante 1
  - Participante 2
duration_minutes: XX
has_transcript: true/false
tags: [meeting, serena]
status: complete
---

# Nome da Reunião

**Data:** DD/MM/YYYY às HH:MM
**Duração:** XX minutos
**Participantes:** Lista de participantes

---

## Resumo

[Conteúdo do summary do Granola]

---

## Notas

[Se houver notas adicionais]

---

## Transcrição

[Se has_transcript for true, incluir transcrição]
[Se false: "*Transcrição não disponível para esta reunião*"]
```

3. **Ao finalizar:**
   - Listar quantas reuniões sincronizadas
   - Listar quantas puladas (já existiam)
   - Mostrar arquivos criados

## Exemplo de uso

```
/sync-meetings        # Últimos 7 dias
/sync-meetings 14     # Últimos 14 dias
/sync-meetings 30     # Último mês
```

## Notas importantes

- Usar kebab-case nos nomes de arquivo
- Remover acentos e caracteres especiais
- `granola_id` evita duplicatas
- Criar pasta `3. Meetings/` se não existir
