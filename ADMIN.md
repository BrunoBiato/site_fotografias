# Admin do Mural de Recados

O admin pode editar e apagar recados direto no site, pelo menu **Iniciar → 🔑 Administrador**.

## Configurar (uma vez só)

No [Firebase Console](https://console.firebase.google.com/project/siteartes-e4df6):

1. **Authentication → Sign-in method:** ative **Email/senha**. Deixe o login **Anônimo** ativado, porque os visitantes usam ele.
2. **Authentication → Users → Adicionar usuário:** crie o seu email e uma senha forte. Não compartilhe a senha nem coloque no código.

No site:

3. Abra **Iniciar → 🔑 Administrador** e entre com esse email e senha.
4. Abra **"Primeira vez?"** e clique em **Copiar regra**. Ela já vem com o seu UID.

De volta ao Firebase:

5. Em **Firestore Database → Regras**, guarde uma cópia das regras atuais.
6. Troque o bloco que libera o mural pela regra copiada. Ela fica dentro de `match /databases/{database}/documents { ... }`.
7. Clique em **Publicar**.

## Atenção

- Se outra regra mais aberta também valer para o mural (por exemplo `match /{document=**} { allow read, write: if true; }`), ela continua liberando edição para qualquer pessoa. Remova ou restrinja essa regra.
- Os botões do site são só visuais. Quem protege os recados é a regra do Firestore.
- Apagar um recado não tem volta.

## Conferir

- Como admin, edite um recado de teste e apague em seguida.
- Clique em **Sair** e confira se os botões somem e se ainda dá para enviar um recado.
