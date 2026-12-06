# RHGD-N00 — validação de transporte e recuperação (DEV)

**Projeto:** RHGD
**Unidade:** RHGD-N00
**Data:** 2026-12-06
**Commit base:** `7acf94f` (RHGD 0.0.1, STANDBY_CANDIDATE)
**Autoridade:** nenhuma. Validação local; não promove, não instala serviço e não altera grants.

## Escopo

Validar, em loopback local, o transporte de `ContextEnvelope`, a fila durável, o ACK
e a reconexão/idempotência do candidato RHGD. Nenhum serviço persistente foi instalado.

## Evidência executada

- Suíte `py -3.14 -m unittest discover -s tests -p 'test_*.py'`: **58/58 PASS**.
- `tests/verify_u_rhgd_12_context_envelope_transport.py`: `RHGD_U12_CONTEXT_ENVELOPE_TRANSPORT=PASS`.
- `tests/verify_u_rhgd_13_persistent_reconnect_idempotency.py`: `RHGD_U13_PERSISTENT_RECONNECT_IDEMPOTENCY=PASS`.
- `tests/test_persistent_envelope_transport.py`: **5/5 PASS**.
- Daemon local: `GET /rhgd/health` -> `{"schema_version":"rhgd-health/1","status":"ok"}`
  (transcript: `docs/validacao/RHGD-N00-health-20261206.txt`).
- `GET /rhgd/metrics` sem autenticação -> HTTP 401; falha fechada, sem exposição de métricas
  (transcript: `docs/validacao/RHGD-N00-metrics-20261206.txt`).
- ACK após persistência e remoção do egress somente após ACK remoto: coberto pelos testes
  `test_http_send_removes_egress_only_after_remote_put_ack` e
  `test_asymmetric_egress_order_and_ack_remove`.
- Reconexão/idempotência: coberta por `test_persistent_envelope_transport.py` e pelo
  verificador U13. O U13 valida o artefato/contrato de evidência registrado; a reconexão
  real sobre overlay WireGuard/IPsec **não foi reexecutada** nesta unidade. O que foi
  reexecutado aqui é o transporte local, a fila SQLite, o ACK e os testes de restart em
  processo/loopback.
- O verificador U12 refere-se explicitamente a
  `tests/verify_u_rhgd_12_context_envelope_transport.py`; a unidade U12 de live capability
  discovery é distinta e não foi usada como prova desta validação.
- Nenhum deploy, restart de serviço, ACL, grant ou banco de produção foi tocado.

## Resultado

`RHGD_N00_TRANSPORT=PASS` em ambiente local de desenvolvimento. A validação não
constitui homologação de produção, federação ou disponibilidade contínua.

## Rollback

Nenhuma alteração operacional foi feita. Reverter este documento remove apenas o
registro; o código e os testes permanecem no commit base.
