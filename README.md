# grudou!: estudo de caso

Plataforma de fidelização gamificada e remarketing para lojas locais, com foco inicial em delivery.

**[Acessar o site](https://grudou.com)** · O código-fonte é privado.

![Página inicial do grudou!](assets/tela-inicial.png)

## O problema

Quem vende por aplicativo de delivery não fica com o contato nem com o histórico do cliente. Sem isso, é difícil trazer a pessoa de volta.

## A solução

```mermaid
flowchart TD
    A[Pedido com QR único] --> B[Cliente se identifica pelo WhatsApp]
    B --> C[Joga e ganha um prêmio]
    C --> D[Volta para usar o cupom]
    D --> E[Completa a cartela de fidelidade]
    E --> A
```

- Roleta, raspadinha e jackpot com prêmios definidos pela loja.
- Carteira de cupons, cartela de fidelidade e programa de indicação.
- Segmentos de remarketing, como clientes inativos, aniversariantes e cupons a vencer.
- Painel com clientes que voltaram, contatos captados e taxa de resgate.

## Decisões técnicas

- **Sorteio no servidor:** pesos, estoque e limite diário são aplicados no back-end; a animação só mostra o resultado.
- **Crédito de uso único:** cada QR vale uma jogada.
- **Integração aberta:** API para receber pedidos e webhooks com assinatura HMAC.
- **Testes automatizados:** cobrem distribuição do sorteio, estoque, ciclo do cupom, fidelidade e regras de LGPD.

## Tecnologias

PHP 8.2+, MySQL, SQLite, JavaScript, impressão térmica de 58 e 80 mm.

---

Desenvolvido por [Marcos Costa](https://github.com/marcoscostaengineer).
