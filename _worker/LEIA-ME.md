# Worker `manoel-acessos` (Cloudflare)

Servidor de login e dos orçamentos salvos do gerador da Manoel Moura Decorações.
Pasta com `_`: o GitHub Pages não publica. O código não tem senha nem chave.

- Administradores: `manoel` e `edduardo` (este fica oculto na lista de acessos).
- A senha de cada administrador é definida no **primeiro acesso** com o login dele
  (mínimo 8 caracteres). Para redefinir: apagar `adm:<login>` no KV e entrar de novo.
- A chave que assina os acessos é criada pelo próprio serviço e guardada no KV (`cfg:chave`).

## Publicar
1. Cloudflare → Workers & Pages → Create → Worker, nome `manoel-acessos` → Deploy.
2. Edit code → apagar tudo → colar `manoel-acessos.js` → Deploy.
3. Settings → Bindings → Add → KV namespace: nome da variável `USUARIOS`,
   namespace `manoel-acessos-usuarios` → Deploy.
