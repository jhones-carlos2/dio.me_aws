Usuário através da sua estação acessa a EC2 Linux através da cli (tendo regra liberada) ou console e vai trabalhando na aplicação oracle que tem banco da dados e um RDS em execução.
A function Lambda coleta os arquivos do filesystem /oracle e banco de dados e salva-os na S3 garantindo assim backup das informações da aplicação e BD.
O RDS tem automatizado a segurança do banco de dados e aplicação de patches de segurança e escalabilidade.
