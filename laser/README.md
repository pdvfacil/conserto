# Personalização a Laser — Dashboard

Painel de controle das gravações a laser (Gamer & Cell × MiLaser), no mesmo padrão e layout
do dashboard de Conserto. Endereço: `https://pdvfacil.github.io/conserto/laser/`

Usa o **mesmo projeto Firebase** e o **mesmo login** do Conserto (arquivo `../firebase-config.js`).
Os dados ficam em coleções separadas:

- `laser_lanc` — um documento por gravação: `data` (AAAA-MM-DD), `ano`, `mes`, `produto`, `tipo`, `qtd`, `valor`, `obs`
- `laser_cfg/listas` — produtos, tipos de gravação, comissão MiLaser e loja parceira

## Quem acessa

O acesso ao Laser fica no campo `laserRole` do documento `usuarios/{uid}`:

| laserRole  | O que pode |
|------------|------------|
| `leitura`  | Ver e imprimir |
| `operador` | Ver, imprimir e lançar/editar/excluir gravações |
| `admin`    | Tudo, inclusive listas, comissão e planilha |

Quem é **Administrador do Conserto** (`role: admin`) é automaticamente administrador do Laser e
é o único que cadastra usuários e libera acessos (⚙️ Configurações → Usuários). Usuários criados
pelo Laser recebem `role: nenhum`, ou seja, não entram no Conserto.

## Regras do Firestore (substituem as atuais)

Firestore Database → aba **Rules** → apagar tudo, colar e clicar em **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function hasUserDoc() {
      return request.auth != null &&
        exists(/databases/$(database)/documents/usuarios/$(request.auth.uid));
    }
    function userData() {
      return get(/databases/$(database)/documents/usuarios/$(request.auth.uid)).data;
    }
    function isAdmin() { return hasUserDoc() && userData().get('role', '') == 'admin'; }
    function hasAccess() { return hasUserDoc() && userData().get('role', '') in ['admin','leitura']; }
    function laserRole() { return hasUserDoc() ? userData().get('laserRole', '') : ''; }
    function isLaserAdmin() { return isAdmin() || laserRole() == 'admin'; }
    function canLaserWrite() { return isLaserAdmin() || laserRole() == 'operador'; }
    function hasLaserAccess() { return canLaserWrite() || laserRole() == 'leitura'; }

    match /lancamentos/{doc} {
      allow read: if hasAccess();
      allow write: if isAdmin();
    }
    match /usuarios/{uid} {
      allow read: if request.auth != null && request.auth.uid == uid;
      allow read, write: if isAdmin();
    }
    match /laser_lanc/{doc} {
      allow read: if hasLaserAccess();
      allow write: if canLaserWrite();
    }
    match /laser_cfg/{doc} {
      allow read: if hasLaserAccess();
      allow write: if isLaserAdmin();
    }
  }
}
```

## Planilha

Em ⚙️ Configurações → Planilha dá para **baixar** todos os lançamentos em .xlsx e **importar**
uma planilha no mesmo formato (abas `Lançamentos` e `Listas`). Importar substitui todos os
lançamentos atuais.
