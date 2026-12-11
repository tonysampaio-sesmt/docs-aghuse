# 🚀 Guia de Workflow Git — Projeto AGHUse

Este documento reúne o fluxo básico de comandos **Git** para acessar o repositório local do **AGHUse**, revisar alterações, preparar o *commit*, sincronizar com o repositório remoto e enviar melhorias.

## 📋 Resumo do Fluxo

1. **Acessar** o diretório do projeto
2. **Verificar** os arquivos alterados
3. **Remover** arquivos indesejados da área de *staging* (se necessário)
4. **Adicionar** os arquivos modificados ao *commit*
5. **Registrar** o *commit* vinculado ao código da OS
6. **Atualizar** a branch local com o remoto (`pull`)
7. **Enviar** as alterações para o repositório (`push`)

---

## 🛠️ Passo a Passo dos Comandos

### 1. Acesse a pasta do projeto
Navegue até o diretório local do **AGHUse**:

```bash
cd [seu_path]/dev/aghuse
```

### 2. Verifique os arquivos modificados
Confira quais arquivos foram criados, alterados ou removidos antes de preparar o envio:

```Bash
git status
```

### 3. Remova arquivos não necessários do commit
Caso algum arquivo indesejado esteja rastreado ou na área de preparação, remova-o do índice sem apagá-lo do disco:

```Bash
git rm --cached [seu_path]/DESNECESSARIO.MF
```

### 4. Adicione os arquivos modificados para o commit
Inclua todos os arquivos modificados:

```Bash
git add .
```
💡 Dica: Se preferir enviar apenas um ou mais arquivos específicos, informe o caminho relativo de cada um no lugar do ponto:

```Bash
git add caminho/para/arquivo1.java caminho/para/arquivo2.xhtml
```

### 5. Faça o commit conforme o código de melhoria da OS
Substitua 999999 pelo número real da sua Ordem de Serviço (OS) / melhoria:

```Bash
git commit -m "desenvolvimento de melhoria #999999 @0"
```

### 6. Atualize o projeto sem perder suas modificações
Recomenda-se executar o git pull antes de enviar para incorporar atualizações recentes do repositório:

```Bash
git pull
```

⚠️ Atenção: Caso ocorram conflitos de merge ao rodar o git pull, resolva-os nos arquivos indicados, faça o add e conclua o commit antes de prosseguir.

### 7. Envie suas melhorias
Publique o commit na branch remota:
```Bash
git push
```

✅ Checklist Rápido Antes do push

[  ] Estou na pasta correta ([seu_path]/dev/aghuse)?

[  ] Revisei os arquivos com git status?

[  ] Removi arquivos desnecessários com git rm --cached (se aplicável)?

[  ] A mensagem do commit contém o código correto da melhoria/OS?

[  ] Rodei git pull e garanti que não há conflitos pendentes?
