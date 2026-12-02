# Settlement Split

Try a two-partner payout calculation using a synthetic ledger. Sales credits of $125.00 and adjustments of −$19.01 leave $105.99 to split. At 60/40 the partners receive $63.59 and $42.40. Adjust the percentage to see how rounding preserves the full payout.

**[Try the interactive demo](https://settlement-split.netlify.app/)** in your browser, or [download the demo HTML file](https://github.com/deanjo/settlement-split-demo/releases/latest/download/settlement-split-demo.html) to try it offline.

**Will my CSV work?** Each row needs a unique reference within its currency, a currency code, and a signed settled amount. You can map different column names. For example, a USD fee of $4.40 is entered as `-4.40`. The tool splits each currency separately and supports USD, EUR, GBP, CAD, AUD, JPY and KWD.

[See the six synthetic input rows](sample-input.csv) and [inspect the actual exported statement](sample-statement.csv). Each source reference carries through to the result. You can also [download both CSVs in one ZIP](https://github.com/deanjo/settlement-split-demo/releases/download/sample-v1.0/settlement-split-worked-example.zip) to check the format in your spreadsheet before buying.

![The offline tool displaying a synthetic payout](preview.png)

The **[full offline tool is $12, paid once through Dodo](https://checkout.dodopayments.com/buy/pdt_0NtBMBvSY5mOei54w30f9?quantity=1)**. Import your settled net entries, keep refunds and fees traceable, and export statements for two partners. The download includes sample files and an optional local converter for Dodo payout-breakdown JSON. Files stay on your device. You arrange transfers separately.

## Using a Stripe automatic payout

Export the **Itemized payout reconciliation** CSV for one automatic payout. If the report spans several payouts, filter to one `automatic_payout_id` first. Select `balance_transaction_id` as the source reference, `currency` as currency, and `net` as the signed amount. The report gives net amounts in major currency units, such as dollars. The fees on each row are already accounted for. Check the total against the settlement you intend to share before confirming it. [Stripe report instructions](https://docs.stripe.com/reports/payout-reconciliation)

A [four-row synthetic example](examples/stripe-automatic-payout/input.csv) run through the offline tool produced [this statement](examples/stripe-automatic-payout/statement.csv). Two sales, a refund and a fee left **$197.61**. With a 60/40 allocation, the shares were **$118.57** and **$79.04**. This check used the documented CSV columns. Stripe API JSON uses different units, and manual or instant payouts need separate reconciliation.

## 中文说明

两位合伙人要分的是结算后实际剩下的钱。一笔 125 美元的销售，扣掉 14 美元退款和 5.01 美元费用，还剩 105.99 美元。六四分后，两人分别是 63.59 和 42.40 美元。

[在线试算](https://settlement-split.netlify.app/)只用合成样例，可以直接拖动比例。需要用自己的账单时，[12 美元一次性购买](https://checkout.dodopayments.com/buy/pdt_0NtBMBvSY5mOei54w30f9?quantity=1)，下载 ZIP，解压后双击 `index.html`。完整工具是英文界面，在本机导入净额 CSV，按币种分别计算，导出的表保留每笔退款、费用和来源编号。双方可据此核对并自行转账。购买前可先[对照示例输入和分账结果（两个 CSV）](https://github.com/deanjo/settlement-split-demo/releases/download/sample-v1.0/settlement-split-worked-example.zip)。每行都需要来源编号、币种和带正负号的结算金额，列名可以自行映射。

[下载中英文免费试算包](https://github.com/deanjo/settlement-split-demo/releases/download/sample-v1.0/settlement-split-demo-bilingual.zip)，解压后打开 `zh/index.html` 即可使用中文版。
