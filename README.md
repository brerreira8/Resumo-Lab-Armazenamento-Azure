# Resumo-Lab-Armazenamento-Azure

# CONTAS DE AMAZENAMENTO
- Deve ter globalmente um nome exclusivo.
   * Trabalhe em escopo global, trate como se fosse o "cpf" do armazenamento.
   * O Azure oferece uma função "randomizar" para gerar esse nome para não conflitar com nada mais a frente.
# REDUNDÂNCIA DE ARMAZENAMENTO
- Isso significa que os dados são guardados em múltiplas cópias automaticamente, para garantir a alta disponibilidade e durabilidade.

# MODELOS DE ARMAZENAMENTO DE REDUNDÂNCIA
- LRS (Armazenamento de redundância local)
  * Datacenter individual na região primária
  * 11 noves de disponibilidade.
   
- ZRS (Armazenamento de redundância de zona)
  * Três zonas de disponibilidade na região primária.
  * 12 noves de disponibilidade.
  
- GRS (Armazenamento de redundância geográfica)
  * Datacenter único no primário e região secudária.
  * 16 noves de disponibilidade.

- GZRS (Armazenamento de redundância de zona geográfica)
  * Três zonas de disponibilidade na região primária e um único datacenter na região secundária.
  * 16 noves de disponibilidade.
 
# BLOB DO AZURE
 - Otimizado para o armazenamento de dados não estruturados, como por exemplo: texto ou dados binários.

# DISCOS DO AZURE
 - Discos para máquinas virtuais, aplicações e outros serviços.

# FILA DO AZURE
 - Serviço de armazenamento de mensagens que fornece armazenamento e reparação para grandes quantidades de mensagens, com até 64 kb cada.

# ARQUIVOS DO AZURE
 - Configura um compartilhamento de arquivos com a rede altamente disponível que pode ser utilizado usando o protocolo "Bloco de mensagens do servidor".

# TABELAS DO AZURE
 - Fornece um opção de chave/atributo para o armazenamento de dados estrututrados não relacionais com um design sem schemas.

# PONTOS DE EXTREMIDADE PÚBLICAS DE SERVIÇO DE ARMAZENAMENTO 
 - Blob -> .blob.core.windows.net

 - Data lake -> .dfs.core.windows.net

 - Arquivos do azure -> .file.core.windows.net

 - Armazenamento de filas -> .queue.core.windows.net

 - Armazenamento de tabelas -> .table.core.windows.net

# CAMADAS DE ACESSO DE ARMAZENAMENTO DO AZURE
 - Frequente:
    * Otimizado para o armazenamento de dados acessados com frequência.
    * Esse modelo cobra menos pelo acesso, e mais pelo armazenamento.

  - Esporádico:
    * Otimizado para o armazenamento de dados acessados com pouco frequência e armazenados pelo menos 30 dias.

  - Frio:
    * Otimizado para o armazenamento de dados acessadosraramente e armazenados pelo menos 90 dias.

  - Arquivo morto:
    * Otimizado para o armazenamento de dados acessados raramente e armazenados por pelos menos 180 dias com requisito de         latência flexível.
    * Esse modelo cobra menos por armazenamento e mais pelo acesso.
