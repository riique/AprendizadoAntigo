# Gerador de Senhas

Crie várias senhas aleatórias em poucos segundos e salve todas em um arquivo de texto. Você escolhe a quantidade e o tamanho; o script combina letras, números e símbolos automaticamente.

## Recursos

- gera uma ou várias senhas por execução;
- aceita o tamanho definido pelo usuário;
- usa letras maiúsculas e minúsculas, números e pontuação;
- exibe as senhas no terminal;
- acrescenta os resultados ao arquivo `Passwords.txt`.

## Requisitos

- Python 3

O projeto usa apenas módulos da biblioteca padrão, portanto não há dependências adicionais.

## Como usar

```bash
git clone https://github.com/riique/Password-Generator.git
cd Password-Generator
python Password-Generator.py
```

Informe quantas senhas deseja gerar e quantos caracteres cada uma deve ter. O arquivo `Passwords.txt` será criado no diretório atual — ou atualizado, caso já exista.

> [!WARNING]
> O script usa o gerador pseudoaleatório do módulo `random`. Ele é adequado para estudo e uso geral, mas não substitui um gerador criptograficamente seguro para credenciais críticas.

## Tecnologias

- Python
- `random`, `string` e `time`

## Contribuição

Sugestões e correções são bem-vindas por issues e pull requests.

## Licença

Distribuído sob a licença MIT. Consulte [LICENSE](LICENSE).
