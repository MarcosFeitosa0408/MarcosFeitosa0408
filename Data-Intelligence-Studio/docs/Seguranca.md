# Segurança e limites · 5.6 beta

[Voltar ao projeto](../README.md)

## Demonstração pública

Os dados fictícios estão incorporados ao painel e podem ser consultados por quem abrir a página. Nunca coloque informações confidenciais no HTML público.

## Aplicação administrativa local

O servidor escuta em 127.0.0.1 e verifica endereço, origem e token de sessão nas requisições POST. Não compartilhe o endereço privado nem grave a janela do terminal. A senha local autoriza somente correções selecionadas. A aplicação deriva a chave com PBKDF2-HMAC-SHA256, sal aleatório e 600 mil iterações. O lote é revalidado antes da aplicação. O arquivo original permanece intacto. A cópia normalizada em valores perde fórmulas e formatação.

O histórico SQLite associa sessões ao conteúdo do original por SHA-256. Pode conter valores anteriores e posteriores. O aplicativo não cifra o banco nem impede alterações por quem controla a conta. O histórico não comprova identidade individual. Proteja também downloads, relatórios, backups e pastas sincronizadas.

## Limites de uso

Aplicação local para uma pessoa e uma importação ativa. Evite abrir sessões simultâneas. Sem permissões corporativas por função, trilha imutável ou restauração automática. Limites de entrada incluem 12 MB, 100 mil registros, 80 colunas e oito abas no XLSX. Confira dados ausentes na fonte. A auditoria não certifica a veracidade dos valores, não executa fórmulas arbitrárias nem valida uma margem manual independente. Valores financeiros exibidos são arredondados. Confira centavos, estornos e regras fiscais com os registros oficiais.

Use bases fictícias para demonstrações. Antes de usar dados reais, valide controle de acesso, minimização de dados, retenção, cópias de segurança, recuperação, desempenho, privacidade e requisitos legais com a empresa. Os testes funcionais desta versão não certificam segurança, conformidade ou escalabilidade em produção.
