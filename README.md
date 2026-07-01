# 🔐 SecurePass — Gerenciador de Senhas Local

Aplicativo mobile desenvolvido em Flutter para resolver um problema pessoal recorrente: senhas de sites/apps usados com pouca frequência (ou acessados só pelo celular) acabam não sendo salvas em gerenciadores como o Google Password Manager, e ficam sem um lugar seguro e organizado pra ficar. O SecurePass nasceu pra cobrir essa lacuna — um cofre de senhas simples, direto no dispositivo.

> 🚧 **Projeto funcional, em fase de testes.** As funcionalidades principais já estão implementadas; ajustes e melhorias seguem em andamento.

> 🔒 O código-fonte deste projeto é privado. Este repositório é uma vitrine com a documentação e visão geral do produto. Para ver uma demonstração ou ter acesso ao código, entre em contato.

---

## 💡 O problema que resolve

Nem toda senha vale a pena (ou é possível) salvar em gerenciadores como o Google Password Manager — seja por serem sites raramente acessados, seja por login feito em contexto diferente do navegador principal. O SecurePass é um espaço dedicado só pra esse tipo de senha "avulsa", com foco em simplicidade de uso no dia a dia.

## ✨ Funcionalidades

- Cadastro e login de usuário via Firebase Authentication
- Desbloqueio por biometria (digital/Face ID), usando autenticação nativa do dispositivo
- Armazenamento das senhas na nuvem via Cloud Firestore (Firebase)
- Interface mobile pensada para uso rápido no celular

*(lista pode ser expandida conforme o app evolui — adicionar categorização, busca, geração de senha, etc. se aplicável)*

---

## 🛠️ Stack técnica

| Camada | Tecnologia |
|---|---|
| Mobile | Flutter / Dart |
| Autenticação | Firebase Authentication |
| Banco de dados | Cloud Firestore (Firebase) |
| Segurança extra | Autenticação biométrica local (`local_auth`) |
| Preferências locais | `shared_preferences` |

> Este projeto também foi minha porta de entrada para aprender Dart, Flutter e integração com Firebase — desenvolvido a partir de uma necessidade real minha, não apenas como exercício acadêmico.

---

## 📸 Capturas de tela

<!-- Adicione aqui prints do app mostrando a tela principal, cadastro de senha, etc. -->

---

## 🚀 Quer ver funcionando?

O projeto está disponível para demonstração ao vivo ou concessão de acesso ao repositório mediante solicitação.

📧 [seu e-mail ou link de contato]
🔗 [LinkedIn]