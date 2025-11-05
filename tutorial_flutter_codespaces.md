# Tutorial: Projeto Flutter com Login e Home no GitHub Codespaces


# Visão Geral

Este tutorial ensina como criar um projeto Flutter no GitHub Codespaces com telas de login e home, baseado na atividade de fixação da disciplina de Usabilidade, Web, Mobile e Games.

## Pré-requisitos

- Conta no GitHub
- Conhecimento básico de Flutter e Dart

## Parte 1: Configuração do GitHub Codespaces

### Passo 1: Criar Repositório no GitHub

1. Acesse [GitHub](https://github.com)
2. Clique em **"New repository"**
3. Configure o repositório:
   - **Repository name**: `flutter-login-app`
   - **Description**: `Aplicativo Flutter com telas de login e home`
   - Marque **"Add a README file"**
   - Escolha **"Public"** ou **"Private"** conforme preferir
4. Clique em **"Create repository"**

### Passo 2: Configurar Codespace

1. No seu repositório recém-criado, clique em **"Code"**
2. Selecione a aba **"Codespaces"**
3. Clique em **"Create codespace on main"**
4. Aguarde a inicialização do ambiente (pode demorar alguns minutos)

### Passo 3: Configurar Flutter no Codespace

1. Abra o terminal integrado (`Ctrl + Shift + '`)
2. Execute os comandos para instalar Flutter:

```bash
# Baixar Flutter SDK
git clone https://github.com/flutter/flutter.git -b stable
export PATH="$PATH:`pwd`/flutter/bin"

# Verificar instalação
flutter doctor
```

3. Configure o Flutter para desenvolvimento web:

```bash
flutter config --enable-web
```

## Parte 2: Criando o Projeto Flutter

### Passo 4: Criar Novo Projeto

1. No terminal, execute:

```bash
flutter create desafio_login
cd desafio_login
```

2. **IMPORTANTE**: Não execute `code .` aqui, pois isso abriria outro contexto e perderia o ambiente Flutter configurado. Continue trabalhando no mesmo terminal e VS Code.

### Passo 5: Configurar Assets

1. Crie a pasta `assets` dentro de `lib`:
   - Clique com botão direito em `lib`
   - Selecione **"New Folder"**
   - Nome: `assets`

2. Baixe os assets necessários:
   - [Nunito.ttf](https://github.com/alexmontanha/aula_login/blob/master/lib/assets/Nunito.ttf)
   - [alucard.jpg](https://github.com/alexmontanha/aula_login/blob/master/lib/assets/alucard.jpg)
   - [leon-avatar.jpg](https://github.com/alexmontanha/aula_login/blob/master/lib/assets/leon-avatar.jpg)
   - [umbrella-logo.jpg](https://github.com/alexmontanha/aula_login/blob/master/lib/assets/umbrella-logo.jpg)

3. Coloque os arquivos na pasta `lib/assets`

### Passo 6: Configurar pubspec.yaml

Edite o arquivo `pubspec.yaml` e adicione a seção de assets:

```yaml
flutter:
  uses-material-design: true
  
  assets:
    - lib/assets/
  
  fonts:
    - family: Nunito
      fonts:
        - asset: lib/assets/Nunito.ttf
```

## Parte 3: Implementando as Telas

### Passo 7: Criar Tela Home

1. Crie o arquivo `lib/home-page.dart`:

```dart
import 'package:flutter/material.dart';

class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text("Home Page"),
        backgroundColor: Colors.blue,
        foregroundColor: Colors.white,
      ),
      body: Container(
        padding: EdgeInsets.all(20),
        child: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: <Widget>[
              CircleAvatar(
                radius: 80,
                backgroundImage: AssetImage('lib/assets/leon-avatar.jpg'),
              ),
              SizedBox(height: 20),
              Text(
                "Bem-vindo, Leon!",
                style: TextStyle(
                  fontSize: 28,
                  fontFamily: 'Nunito',
                  fontWeight: FontWeight.bold,
                  color: Colors.blue[800],
                ),
              ),
              SizedBox(height: 10),
              Text(
                "Agente da Umbrella Corporation",
                style: TextStyle(
                  fontSize: 16,
                  fontFamily: 'Nunito',
                  color: Colors.grey[600],
                ),
              ),
              SizedBox(height: 40),
              Container(
                width: double.infinity,
                child: ElevatedButton(
                  style: ElevatedButton.styleFrom(
                    backgroundColor: Colors.red,
                    foregroundColor: Colors.white,
                    padding: EdgeInsets.symmetric(vertical: 15),
                    shape: RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(8),
                    ),
                  ),
                  onPressed: () {
                    Navigator.pop(context);
                  },
                  child: Text(
                    "Logout",
                    style: TextStyle(
                      fontSize: 16,
                      fontFamily: 'Nunito',
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

### Passo 8: Criar Pasta e Tela de Login

1. Crie a pasta `lib/login`
2. Crie o arquivo `lib/login/login-page.dart`:

```dart
import 'package:flutter/material.dart';
import '../home-page.dart';

class LoginPage extends StatefulWidget {
  @override
  _LoginPageState createState() => _LoginPageState();
}

class _LoginPageState extends State<LoginPage> {
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        decoration: BoxDecoration(
          gradient: LinearGradient(
            begin: Alignment.topCenter,
            end: Alignment.bottomCenter,
            colors: [
              Colors.blue[800]!,
              Colors.blue[600]!,
              Colors.blue[400]!,
            ],
          ),
        ),
        child: Center(
          child: SingleChildScrollView(
            padding: EdgeInsets.all(32),
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: <Widget>[
                // Logo
                Container(
                  width: 120,
                  height: 120,
                  decoration: BoxDecoration(
                    shape: BoxShape.circle,
                    image: DecorationImage(
                      image: AssetImage('lib/assets/umbrella-logo.jpg'),
                      fit: BoxFit.cover,
                    ),
                  ),
                ),
                SizedBox(height: 40),
                
                // Título
                Text(
                  "Umbrella Corp",
                  style: TextStyle(
                    fontSize: 32,
                    fontFamily: 'Nunito',
                    fontWeight: FontWeight.bold,
                    color: Colors.white,
                  ),
                ),
                SizedBox(height: 8),
                Text(
                  "Sistema de Acesso",
                  style: TextStyle(
                    fontSize: 16,
                    fontFamily: 'Nunito',
                    color: Colors.white70,
                  ),
                ),
                SizedBox(height: 40),
                
                // Campo Email
                Container(
                  decoration: BoxDecoration(
                    color: Colors.white,
                    borderRadius: BorderRadius.circular(8),
                    boxShadow: [
                      BoxShadow(
                        color: Colors.black12,
                        blurRadius: 10,
                        offset: Offset(0, 5),
                      ),
                    ],
                  ),
                  child: TextField(
                    controller: _emailController,
                    decoration: InputDecoration(
                      labelText: "Email",
                      prefixIcon: Icon(Icons.email, color: Colors.blue[800]),
                      border: OutlineInputBorder(
                        borderRadius: BorderRadius.circular(8),
                        borderSide: BorderSide.none,
                      ),
                      filled: true,
                      fillColor: Colors.white,
                      fontFamily: 'Nunito',
                    ),
                  ),
                ),
                SizedBox(height: 16),
                
                // Campo Senha
                Container(
                  decoration: BoxDecoration(
                    color: Colors.white,
                    borderRadius: BorderRadius.circular(8),
                    boxShadow: [
                      BoxShadow(
                        color: Colors.black12,
                        blurRadius: 10,
                        offset: Offset(0, 5),
                      ),
                    ],
                  ),
                  child: TextField(
                    controller: _passwordController,
                    obscureText: true,
                    decoration: InputDecoration(
                      labelText: "Senha",
                      prefixIcon: Icon(Icons.lock, color: Colors.blue[800]),
                      border: OutlineInputBorder(
                        borderRadius: BorderRadius.circular(8),
                        borderSide: BorderSide.none,
                      ),
                      filled: true,
                      fillColor: Colors.white,
                      fontFamily: 'Nunito',
                    ),
                  ),
                ),
                SizedBox(height: 24),
                
                // Botão Login
                Container(
                  width: double.infinity,
                  child: ElevatedButton(
                    style: ElevatedButton.styleFrom(
                      backgroundColor: Colors.red,
                      foregroundColor: Colors.white,
                      padding: EdgeInsets.symmetric(vertical: 16),
                      shape: RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(8),
                      ),
                      elevation: 5,
                    ),
                    onPressed: () {
                      // Validação simples
                      if (_emailController.text.isNotEmpty && 
                          _passwordController.text.isNotEmpty) {
                        Navigator.push(
                          context,
                          MaterialPageRoute(builder: (context) => HomePage()),
                        );
                      } else {
                        ScaffoldMessenger.of(context).showSnackBar(
                          SnackBar(
                            content: Text("Preencha todos os campos"),
                            backgroundColor: Colors.red,
                          ),
                        );
                      }
                    },
                    child: Text(
                      "LOG IN",
                      style: TextStyle(
                        fontSize: 16,
                        fontFamily: 'Nunito',
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                  ),
                ),
                SizedBox(height: 16),
                
                // Link Esqueci a Senha
                TextButton(
                  onPressed: () {
                    // Implementar recuperação de senha
                  },
                  child: Text(
                    "Esqueci minha senha",
                    style: TextStyle(
                      color: Colors.white70,
                      fontFamily: 'Nunito',
                    ),
                  ),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

### Passo 9: Configurar main.dart

Substitua o conteúdo de `lib/main.dart`:

```dart
import 'package:flutter/material.dart';
import 'login/login-page.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Desafio Login',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        primarySwatch: Colors.blue,
        fontFamily: 'Nunito',
      ),
      home: LoginPage(),
    );
  }
}
```

## Parte 4: Executando o Projeto

### Passo 10: Testar no Navegador

1. No terminal, execute:

```bash
flutter run -d web-server
```

2. Aguarde a compilação. O Flutter iniciará um servidor web local
3. Acesse o endereço mostrado no terminal (geralmente `http://localhost:porta`)

### Passo 11: Funcionalidades

- **Tela de Login**: 
  - Campos de email e senha
  - Validação básica
  - Botão de login que navega para home
  - Link "Esqueci minha senha"

- **Tela Home**:
  - Avatar do usuário
  - Informações de perfil
  - Botão de logout

## Parte 5: Versionamento no GitHub

### Passo 12: Commit e Push

1. Adicione os arquivos ao Git:

```bash
git add .
git commit -m "Implementação inicial: telas de login e home"
git push origin main
```

### Passo 13: Configurar GitHub Pages (Opcional)

Para hospedar o app na web:

1. Execute:

```bash
flutter build web
```

2. Configure GitHub Pages nas configurações do repositório

## Conclusão

Você criou com sucesso um aplicativo Flutter com telas de login e home no GitHub Codespaces. O projeto inclui:

- ✅ Configuração completa do ambiente Flutter no Codespaces
- ✅ Tela de login responsiva com validação
- ✅ Tela home com perfil do usuário
- ✅ Navegação entre telas
- ✅ Assets personalizados (fonte e imagens)
- ✅ Versionamento no GitHub

## Próximos Passos

- Implementar autenticação real
- Adicionar persistência de dados
- Criar mais telas e funcionalidades
- Implementar testes automatizados
- Deploy em produção

## Recursos Adicionais

- [Documentação Flutter](https://docs.flutter.dev/)
- [GitHub Codespaces](https://github.com/features/codespaces)
- [Material Design](https://material.io/)