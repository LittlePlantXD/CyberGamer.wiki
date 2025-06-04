# Guia Completo de Criptografia com GPG

## Criptografia Simétrica

### Encriptar:
```bash
gpg --symmetric meu_segredo.txt
```

### Decriptar:
```bash
gpg --decrypt meu_segredo.txt.gpg > meu_segredo_revelado.txt
```

### Escolher o Algoritmo de Criptografia:
```bash
gpg --cipher-algo TWOFISH --symmetric teste_especifico.txt
```

---

## Criptografia Assimétrica

### Criar chave pública e privada:
```bash
gpg --full-generate-key
```

### Ajustar o Cache da Senha (5 minutos):
```bash
nano ~/.gnupg/gpg-agent.conf
```

**Adicione:**
```
default-cache-ttl 300
```

### Definir o Servidor de Chaves Padrão:
```bash
nano ~/.gnupg/gpg.conf
```

**Adicione:**
```
keyserver https://keys.openpgp.org
```

### Reiniciar o agent:
```bash
gpg-connect-agent reloadagent /bye
```

---

## Enviando o Arquivo Criptografado para o Professor

### Passo 1: Obter a Chave Pública do Destinatário

#### Opção A: Buscar no servidor público:
```bash
gpg --search-keys "<email@destinatario.com>"
```

#### Opção B: Importar a chave de um arquivo:
```bash
gpg --import <caminho/para/chave_publica.asc>
```

### Passo 2: Validar e Confiar na Chave

#### A. Verificar a Impressão Digital:
```bash
gpg --fingerprint "<email@destinatario.com>"
```

#### B. Definir Nível de Confiança:
```bash
gpg --edit-key "<email@destinatario.com>"
```
**Comandos interativos:**
```
trust
5
y
quit
```

### Passo 3: Criptografar e Assinar o Arquivo
```bash
gpg --encrypt --sign --recipient "<email@destinatario.com>" --armor -o "<nome_do_arquivo_protegido.asc>" "<caminho/do/arquivo_original.pdf>"
```

> O sistema pedirá sua senha para autorizar a assinatura.

---

## Dúvida: Como o GPG sabe qual chave privada usar?

- Se você só tem uma chave, ele usa essa.
- Se tiver várias, pode usar a opção:
```bash
--local-user "seuemail@exemplo.com"
```

> Sempre será solicitada a senha da chave privada.

### Criar seu par de chaves (caso ainda não tenha):
```bash
gpg --full-generate-key
```

---

## Guia Rápido GPG: Decriptar um Arquivo Recebido

### Passo 1: Obter a Chave Pública do Remetente

#### Opção A: Buscar no servidor público:
```bash
gpg --search-keys "<email@remetente.com>"
```

#### Opção B: Importar de um arquivo:
```bash
gpg --import <caminho/para/chave_publica_remetente.asc>
```

### Passo 2: Decriptar e Salvar o Arquivo
```bash
gpg --decrypt -o "<nome_do_arquivo_restaurado.pdf>" "<arquivo_recebido.asc>"
```

- `-o "<nome_do_arquivo_restaurado.pdf>"`: define o nome do arquivo de saída
- `"<arquivo_recebido.asc>"`: o arquivo criptografado

> O sistema pedirá a senha da sua chave privada.

### Passo 3: Interpretar o Resultado

#### Confirmação da Assinatura:
```
gpg: Good signature from "Nome do Remetente <email@remetente.com>"
```

#### Aviso de Confiança:
```
gpg: WARNING: This key is not certified with a trusted signature!
```

> Defina a confiança com:
```bash
gpg --edit-key <email@remetente.com>
```

---

### ✅ Resultado Final:
O arquivo `<nome_do_arquivo_restaurado.pdf>` foi restaurado com sucesso e pode ser aberto com segurança.
