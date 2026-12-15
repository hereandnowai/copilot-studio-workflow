# Test cases: Supplier delivery check

The sample file has 5 rows. Counts: On time 2 (PO-5001, PO-5005), Late 2 (PO-5002, PO-5004), Short shipment 1 (PO-5003).

| # | Input (PO / Supplier / delivery note text) | Expected category and branch | Expected output |
|---|--------------------------------------------|------------------------------|-----------------|
| 1 | PO-5001 / Northgate Fasteners / "Expected 2026-12-10, received 2026-12-10, 500 of 500." | On time: Yes | A row is added to "DeliveryLog" with PO-5001, Northgate Fasteners and On time. No email is sent. |
| 2 | PO-5002 / Blue Harbor Plastics / "Expected 2026-12-11, received 2026-12-14, 300 of 300." | Late: No | The buyer approves. An email goes to buyer@example.com with subject "Delivery issue: PO-5002" and the body says the delivery is Late. |
| 3 | PO-5003 / Kestrel Metals / "Expected 2026-12-12, received 2026-12-12, 150 of 200." | Short shipment: No | The buyer rejects. No email is sent. Activity shows the run ended at Human review. |
