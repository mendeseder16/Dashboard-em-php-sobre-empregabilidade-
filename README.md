# Estrutura do Projeto

1. Configuração do Banco de Dados: Crie uma tabela com dados de emprego.
2. Arquivo de Conexão (db.php): Conecte-se ao banco de dados.
3. Arquivo Principal (index.php): Busque e exiba os dados em um dashboard.

# Passo 1: Criar a Tabela no Banco de Dados

Execute o seguinte comando SQL para criar uma tabela chamada `empregos`:

```sql
CREATE TABLE empregos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    cargo VARCHAR(100),
    salario DECIMAL(10, 2),
    localizacao VARCHAR(100),
    data_publicacao DATE
);
```

Popule a tabela com alguns dados de exemplo.

# Passo 2: Criar o Arquivo de Conexão (db.php)

```php
<?php
$host = 'localhost';
$db = 'seu_banco_de_dados';
$user = 'seu_usuario';
$pass = 'sua_senha';

try {
    $conn = new PDO("mysql:host=$host;dbname=$db", $user, $pass);
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
    echo "Connection failed: " . $e->getMessage();
}
?>
```

# Passo 3: Criar o Arquivo Principal (index.php)

```php
<?php
include 'db.php';

$query = $conn->query("SELECT * FROM empregos");
$empregos = $query->fetchAll(PDO::FETCH_ASSOC);
?>

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard de Emprego</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css">
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        table { width: 100%; border-collapse: collapse; }
        th, td { padding: 10px; text-align: left; border: 1px solid #dddddd; }
        th { background-color: #f2f2f2; }
    </style>
</head>
<body>

<h1>Dashboard de Emprego</h1>

<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>Cargo</th>
            <th>Salário</th>
            <th>Localização</th>
            <th>Data de Publicação</th>
        </tr>
    </thead>
    <tbody>
        <?php foreach ($empregos as $emprego): ?>
        <tr>
            <td><?php echo $emprego['id']; ?></td>
            <td><?php echo $emprego['cargo']; ?></td>
            <td><?php echo 'R$' . number_format($emprego['salario'], 2, ',', '.'); ?></td>
            <td><?php echo $emprego['localizacao']; ?></td>
            <td><?php echo date('d/m/Y', strtotime($emprego['data_publicacao'])); ?></td>
        </tr>
        <?php endforeach; ?>
    </tbody>
</table>

</body>
</html>
```

# Considerações Finais

1. Banco de Dados: Certifique-se de ajustar os parâmetros de conexão e de criar a tabela com dados reais.
2. Segurança: Para ambientes de produção, considere usar medidas de segurança, como Prepared Statements para evitar SQL Injection.
3. Estilização: Você pode usar CSS adicional ou frameworks como Bootstrap para melhorar o visual do dashboard.

