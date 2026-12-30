# SWIFT MT and ISO 20022 MX examples

Fictional FIN and XML pairs for learning and migration testing. These files contain no live transactions. This collection is independent of Swift and ISO. It cannot certify market compliance.

Each single-page folder contains one FIN input and one XML file. For **comparison** the XML is a second input, often deliberately different. For **conversion** it is a hand-written expected result under the example choices. Compare XML ignoring whitespace between tags. A matching result covers selected fields only.

[Browse examples](https://mtmxdesk.com/guides/examples) · [How results are tested](https://mtmxdesk.com/guides/methodology) · [Checks and limitations](https://mtmxdesk.com/guides/iso20022-xml-validation)

## Three tests to start with

- Compare the MT103 and pacs.008 pair. Expect two differences, USD 50 and one settlement day. Try the separate standard conversion pair to see the unchanged amount and date.
- Match MT535 to semt.002 by account, ISIN and safekeeping place. At the US location, 25 units move from available to unavailable in the comparison XML. Both totals are 1,000.
- Follow the MT543 instruction through MT543 CANC to MT548 CAST. Match PREV to the original instruction and RELA to the cancellation request. The reply is pending.

## Multi-page custody test

Open the three FIN files from [MT535 and semt.002.001.12](./securities/mt535-semt002-pages/) on one side of Compare and both XML files on the other. Try any order. The three positions line up across different page boundaries. All aggregate quantities agree. In the US position, available units are 750 vs 725 and unavailable units are 250 vs 275.

Remove MT page 2 to see the gap. Include it twice to test an identical resend. Change the second copy to see the conflict. [Holdings guide](https://mtmxdesk.com/guides/mt535-semt002-holdings)

## Edge cases

The MT210 notification lacks a debtor. The MT202 COV underlying name differs. The MT940 statements each balance while the second debit differs by USD 50. The minimal conversion has no UETR. These are intentional review exercises. Never send a sample to a production network or submit live messages in an issue.

## Expected results for MT–MX Diff 0.9.6

### Payments

| Files | XML version | Expected outcome | What to inspect | Reproduce |
|---|---|---|---|---|
| [MT103 vs pacs.008 example](./payments/mt103-pacs008/) | pacs.008.001.08 | Different (10 unchecked) | The settlement amount differs by USD 50 and the date by one day. Check 32A before looking at party names. | [Case](https://mtmxdesk.com/guides/example-mt103-pacs008) |
| [MT202 CORE vs pacs.009 example](./payments/mt202-pacs009/) | pacs.009.001.08 | Needs review (9 unchecked) | Follow USD 3,750,000 through a CORE transfer and trace TRSY26121504 separately from the sender reference. | [Case](https://mtmxdesk.com/guides/example-mt202-pacs009) |
| [MT202 COV vs pacs.009 example](./payments/mt202cov-pacs009/) | pacs.009.001.08 | Different (9 unchecked) | Trace the two occurrences of 57A across the cover and customer legs. An amount match alone can hide a difference. | [Case](https://mtmxdesk.com/guides/example-mt202cov-pacs009) |
| [MT205 CORE vs pacs.009 example](./payments/mt205-pacs009/) | pacs.009.001.08 | Different (9 unchecked) | Start with USD 1,642,000 in 32A and inspect the differing row before treating the institution transfer as reconciled. | [Case](https://mtmxdesk.com/guides/example-mt205-pacs009) |
| [MT205 COV vs pacs.009 example](./payments/mt205cov-pacs009/) | pacs.009.001.08 | Different (9 unchecked) | Locate USD 25,360.40 on the cover leg and check the underlying parties independently of the settlement amount. | [Case](https://mtmxdesk.com/guides/example-mt205cov-pacs009) |
| [MT103 return vs pacs.004 example](./payments/mt103retn-pacs004/) | pacs.004.001.09 | Needs review (30 unchecked) | Read /RETN/ in field 72 first. Trace the return reference separately from the original payment and review unchecked values. | [Case](https://mtmxdesk.com/guides/example-mt103retn-pacs004) |

### Cash reporting

| Files | XML version | Expected outcome | What to inspect | Reproduce |
|---|---|---|---|---|
| [MT900 vs camt.054 example](./cash-reporting/mt900-camt054/) | camt.054.001.08 | Needs review (16 unchecked) | Match debit reference DB2612150817 to the MT950 entry. Check the debit indicator separately from the unsigned USD amount. | [Case](https://mtmxdesk.com/guides/example-mt900-camt054) |
| [MT910 vs camt.054 example](./cash-reporting/mt910-camt054/) | camt.054.001.08 | Needs review (16 unchecked) | Find credit reference CR2612150924 on the MT950 statement. Check both the credit direction and USD 1,200,000.50. | [Case](https://mtmxdesk.com/guides/example-mt910-camt054) |
| [MT940 vs camt.053 example](./cash-reporting/mt940-camt053/) | camt.053.001.08 | Different (21 unchecked) | The MT closes at USD 71,954.50 and the XML at USD 71,904.50. Trace the second entry before adjusting the balance. | [Case](https://mtmxdesk.com/guides/example-mt940-camt053) |
| [MT950 vs camt.053 example](./cash-reporting/mt950-camt053/) | camt.053.001.08 | Different (21 unchecked) | Reconcile the MT900 debit and MT910 credit against this account statement. Inspect the closing balance after matching entries. | [Case](https://mtmxdesk.com/guides/example-mt950-camt053) |
| [MT942 vs camt.052 example](./cash-reporting/mt942-camt052/) | camt.052.001.08 | Different (22 unchecked) | Start with the two intraday entries. Recalculate the debit and credit totals separately before comparing the XML report. | [Case](https://mtmxdesk.com/guides/example-mt942-camt052) |
| [MT941 vs camt.052 example](./cash-reporting/mt941-camt052/) | camt.052.001.08 | Different (11 unchecked) | Trace the opening balance of USD 235,000 through 90D and 90C to the closing balance. Compare the totals with MT942. | [Case](https://mtmxdesk.com/guides/example-mt941-camt052) |
| [MT210 vs camt.057 example](./cash-reporting/mt210-camt057/) | camt.057.001.06 | Needs review (14 unchecked) | The notice announces expected funds of USD 1,200,000.50. Inspect the message error before using this as a test input. | [Case](https://mtmxdesk.com/guides/example-mt210-camt057) |
| [MT920 vs camt.060 example](./cash-reporting/mt920-camt060/) | camt.060.001.05 | Needs review (12 unchecked) | Field 12 requests an MT941 report. Follow reference RQT2612151245 into the MT941 example and distinguish request from response. | [Case](https://mtmxdesk.com/guides/example-mt920-camt060) |

### Securities holdings and settlement

| Files | XML version | Expected outcome | What to inspect | Reproduce |
|---|---|---|---|---|
| [MT540 vs sese.023 example](./securities/mt540-sese023/) | sese.023.001.13 | Same for checked fields (5 unchecked) | Check RECE and FREE together. Change only the movement to DELI in a test copy and inspect the direction result. | [Case](https://mtmxdesk.com/guides/example-mt540-sese023) |
| [MT541 vs sese.023 example](./securities/mt541-sese023/) | sese.023.001.13 | Needs review (5 unchecked) | Separate the face amount of 250,000 from GBP 248,750 payable. Follow the receipt to the MT545 confirmation. | [Case](https://mtmxdesk.com/guides/example-mt541-sese023) |
| [MT542 vs sese.023 example](./securities/mt542-sese023/) | sese.023.001.13 | Different (6 unchecked) | Inspect the three differences on this free delivery before tracing the custody chain and the related MT546 confirmation. | [Case](https://mtmxdesk.com/guides/example-mt542-sese023) |
| [MT543 vs sese.023 example](./securities/mt543-sese023/) | sese.023.001.13 | Same for checked fields (7 unchecked) | Check DELI and APMT with the settlement amount of EUR 101,850. Follow FICT543D001 into the MT547 confirmation. | [Case](https://mtmxdesk.com/guides/example-mt543-sese023) |
| [MT544 vs sese.025 example](./securities/mt544-sese025/) | sese.025.001.13 | Needs review (7 unchecked) | Trace the receipt of 1,000 units to FICT540A001 and check the planned settlement date separately from the effective date. | [Case](https://mtmxdesk.com/guides/example-mt544-sese025) |
| [MT545 vs sese.025 example](./securities/mt545-sese025/) | sese.025.001.13 | Needs review (10 unchecked) | Match the paid receipt to FICT541B001. Compare the settled face amount of 250,000 with the separate GBP cash leg. | [Case](https://mtmxdesk.com/guides/example-mt545-sese025) |
| [MT546 vs sese.025 example](./securities/mt546-sese025/) | sese.025.001.13 | Needs review (7 unchecked) | Follow the free delivery of 5,000 units to FICT542C001. Check movement and payment codes before reading the quantity. | [Case](https://mtmxdesk.com/guides/example-mt546-sese025) |
| [MT547 vs sese.025 example](./securities/mt547-sese025/) | sese.025.001.13 | Needs review (8 unchecked) | Locate FICT543D001 on both sides. Distinguish EUR 101,850 of settlement money from the face amount of 100,000. | [Case](https://mtmxdesk.com/guides/example-mt547-sese025) |
| [MT548 vs sese.024 example](./securities/mt548-sese024/) | sese.024.001.14 | Needs review (8 unchecked) | Matching is complete but settlement is pending. Follow the FUTU reason back to the instruction rather than marking it settled. | [Case](https://mtmxdesk.com/guides/example-mt548-sese024) |
| [MT541 cancellation vs sese.020 example](./securities/mt541canc-sese020/) | sese.020.001.09 | Needs review (11 unchecked) | Follow PREV from FICT541X001 to the original receipt FICT541B001. A cancellation request alone leaves the outcome open. | [Case](https://mtmxdesk.com/guides/example-mt541canc-sese020) |
| [MT543 cancellation vs sese.020 example](./securities/mt543canc-sese020/) | sese.020.001.09 | Needs review (13 unchecked) | Trace the cancellation request FICT543X001 back to FICT543D001 and forward to the MT548 cancellation status. | [Case](https://mtmxdesk.com/guides/example-mt543canc-sese020) |
| [MT548 cancellation status vs sese.027 example](./securities/mt548cast-sese027/) | sese.027.001.09 | Needs review (10 unchecked) | CPRC and CANP report a pending cancellation. Follow RELA to FICT543X001 before looking up the original delivery. | [Case](https://mtmxdesk.com/guides/example-mt548cast-sese027) |
| [MT535 vs semt.002 example with a 25-unit difference](./securities/mt535-semt002/) | semt.002.001.12 | Different (8 unchecked) | The US position totals 1,000 on both sides. Available falls from 750 to 725 and unavailable rises from 250 to 275. The GB position is unchanged. | [Case](https://mtmxdesk.com/guides/example-mt535-semt002) |
| [MT535 consolidated holdings and semt.002 sub-accounts](./securities/mt535-semt002-sub-accounts/) | semt.002.001.12 | Needs review (8 unchecked) | Match the sub-account IDs despite the reversed order. N50 in sub-account B corresponds to SHOR and 50 units. | [Case](https://mtmxdesk.com/guides/example-mt535-semt002-sub-accounts) |
| [MT535 with no holdings and an empty semt.002 report](./securities/mt535-semt002-empty/) | semt.002.001.12 | Needs review (8 unchecked) | ACTI N and a false activity indicator omit positions. An empty statement is different from a reported zero balance. | [Case](https://mtmxdesk.com/guides/example-mt535-semt002-empty) |

### MT103 conversion

Use Run MT103 demo on the linked page. The test supplies SYN-MSG-0001, 2026-12-15T09:30:00+00:00, INDA and SYN-E2E-0001. Check the mapping choices on each page.

| Files | XML version | Expected outcome | What to inspect | Reproduce |
|---|---|---|---|---|
| [MT103 to pacs.008 example · Missing agents](./conversion/mt103-pacs008-minimal/) | pacs.008.001.08 | Generated with review required | Supply sender and receiver as agents for this example. A missing UETR stays absent and needs review. | [Case](https://mtmxdesk.com/guides/example-mt103-pacs008-minimal) |
| [MT103 to pacs.008 example · Shared charges](./conversion/mt103-pacs008-standard/) | pacs.008.001.08 | Generated with review required | Follow USD 18,425.50 and the original date through conversion. Inspect block 3 field 108 in the loss report. | [Case](https://mtmxdesk.com/guides/example-mt103-pacs008-standard) |
| [MT103 to pacs.008 example · Structured parties](./conversion/mt103-pacs008-structured/) | pacs.008.001.08 | Generated | Trace numbered fields 50F and 59F and compare the original UETR with the payment identifier in the XML. | [Case](https://mtmxdesk.com/guides/example-mt103-pacs008-structured) |
| [MT103 to pacs.008 example · FX settlement](./conversion/mt103-pacs008-fx/) | pacs.008.001.08 | Generated with review required | Trace EUR 1,000 instructed through a rate of 1.085 to USD 1,085 settled. Keep the currency on each amount. | [Case](https://mtmxdesk.com/guides/example-mt103-pacs008-fx) |
| [MT103 to pacs.008 example · OUR fees](./conversion/mt103-pacs008-our/) | pacs.008.001.08 | Generated with review required | Check the JPY 1,500 fee in field 71G and the supplied charge agent SYNGJPJTXXX. Confirm that ChrgBr reads DEBT. | [Case](https://mtmxdesk.com/guides/example-mt103-pacs008-our) |
| [MT103 to pacs.008 example · BEN fees](./conversion/mt103-pacs008-ben/) | pacs.008.001.08 | Generated with review required | Trace the EUR 5.50 fee and the supplied agent SYNINL2AXXX. Inspect the instruction after stripping the /ACC/ prefix. | [Case](https://mtmxdesk.com/guides/example-mt103-pacs008-ben) |
