# MySQL Queries

## Tally up adjustment_events that have not been sent 
additional variations -> [shipify-billing-production](https://cloud-portal-apps-a-us-east1-5.shopifycloud.com/namespaces/shipify-cloud/add_ons/cloudsqls/shipify-billing-production/client?q=select%20%0A%20%20cit.carrier%2C%0A%20%20doc.provider%2C%0A%20%20doc.source_name%2C%0A%20%20--%20cit.currency%2C%0A%20%20sum(aec.amount)%20as%20charges_total%2C%0A%20%20aec.currency%2C%0A%20%20--%20SUM(cit.amount)%20AS%20total%2C%0A%20%20GROUP_CONCAT(DISTINCT%20doc.id)%20AS%20document_ids%0A%20%20from%20adjustment_events%20as%20ae%0A%20%20inner%20join%20adjustment_event_charges%20As%20aec%20on%20aec.id%20%3D%20ae.charge_id%0A%20%20INNER%20JOIN%20carrier_invoice_transactions%20AS%20cit%20ON%20cit.charge_id%20%3D%20ae.charge_id%0A%20%20INNER%20JOIN%20etl_source_documents%20AS%20doc%20ON%20doc.id%20%3D%20cit.document_id%0A%20%20where%20ae.sent%20%3D%20false%0A%20%20and%20%60ae%60.%60is_not_deleted%60%20%3D%20TRUE%20%0A%20%20and%20ae.status%20%3D%20%27unprocessed%27%0A%20%20group%20by%20cit.carrier%2C%20doc.provider%2C%20doc.source_name%2C%20aec.currency%20--%20cit.currency%0A%20%20%0A--%20select%20%0A--%20%20%20cit.carrier%2C%0A--%20%20%20doc.provider%2C%0A--%20%20%20doc.source_name%2C%0A--%20%20%20cit.currency%2C%0A--%20%20%20SUM(cit.amount)%20AS%20total%2C%0A--%20%20%20GROUP_CONCAT(DISTINCT%20doc.id)%20AS%20document_ids%0A--%20%20%20from%20adjustment_events%20as%20ae%0A--%20%20%20INNER%20JOIN%20carrier_invoice_transactions%20AS%20cit%20ON%20cit.charge_id%20%3D%20ae.charge_id%0A--%20%20%20INNER%20JOIN%20etl_source_documents%20AS%20doc%20ON%20doc.id%20%3D%20cit.document_id%0A--%20%20%20where%20ae.sent%20%3D%20false%0A--%20%20%20and%20%60ae%60.%60is_not_deleted%60%20%3D%20TRUE%20%0A--%20%20%20and%20ae.status%20%3D%20%27unprocessed%27%0A--%20%20%20group%20by%20cit.carrier%2C%20doc.provider%2C%20doc.source_name%2C%20cit.currency%0A%20%20%0A--%20select%20%0A--%20%20%20cit.carrier%2C%0A--%20%20%20doc.provider%2C%0A--%20%20%20doc.source_name%2C%0A--%20%20%20cit.currency%2C%0A--%20%20%20SUM(cit.amount)%20AS%20total%2C%0A--%20%20%20JSON_ARRAYAGG(DISTINCT%20doc.id)%20AS%20document_ids%0A--%20%20%20from%20adjustment_events%20%0A--%20%20%20INNER%20JOIN%20carrier_invoice_transactions%20AS%20cit%20ON%20cit.charge_id%20%3D%20adjustment_events.charge_id%0A--%20%20%20INNER%20JOIN%20etl_source_documents%20AS%20doc%20ON%20doc.id%20%3D%20cit.document_id%0A--%20%20%20where%20adjustment_events.sent%20%3D%20false%0A--%20%20%20and%20%60adjustment_events%60.%60is_not_deleted%60%20%3D%20TRUE%20%0A--%20%20%20and%20adjustment_events.status%20%3D%20%27unprocessed%27%0A--%20%20%20group%20by%20cit.carrier%2C%20doc.provider%2C%20doc.source_name%2C%20cit.currency)
```
select 
  cit.carrier,
  doc.provider,
  doc.source_name,
  -- cit.currency,
  sum(aec.amount) as charges_total,
  aec.currency,
  -- SUM(cit.amount) AS total,
  GROUP_CONCAT(DISTINCT doc.id) AS document_ids
  from adjustment_events as ae
  inner join adjustment_event_charges As aec on aec.id = ae.charge_id
  INNER JOIN carrier_invoice_transactions AS cit ON cit.charge_id = ae.charge_id
  INNER JOIN etl_source_documents AS doc ON doc.id = cit.document_id
  where ae.sent = false
  and `ae`.`is_not_deleted` = TRUE 
  and ae.status = 'unprocessed'
  group by cit.carrier, doc.provider, doc.source_name, aec.currency -- cit.currency
```

## View Sent Adjustments for 'piece_shape_difference' that have original_value and have 'Unknown' for actual_value (endicia)
[query](https://cloud-portal-apps-a-us-east1-5.shopifycloud.com/namespaces/shipify-cloud/add_ons/cloudsqls/shipify-billing-production/client?q=SELECT%20charges.label_id%2C%20charges.amount%2C%20%27%3A%27%20%2Creasons.*%0AFROM%20adjustment_event_charges%20as%20charges%0AJOIN%20adjustment_events%20as%20events%20ON%20charges.id%20%3D%20events.charge_id%0AJOIN%20adjustment_event_reasons%20as%20reasons%20ON%20events.id%20%3D%20reasons.adjustment_event_id%0AWHERE%20reasons.reason_code%20%3D%20%27piece_shape_difference%27%20and%20actual_value%20%3D%20%27Unknown%27%20and%20events.sent%20%3D%201)
```
SELECT charges.label_id, charges.amount, ':' ,reasons.*
FROM adjustment_event_charges as charges
JOIN adjustment_events as events ON charges.id = events.charge_id
JOIN adjustment_event_reasons as reasons ON events.id = reasons.adjustment_event_id
WHERE reasons.reason_code = 'piece_shape_difference' and actual_value = 'Unknown' and events.sent = 1
```

## List charge items for a label
[query](https://cloud-portal-apps-a-us-east1-5.shopifycloud.com/namespaces/shipify-cloud/add_ons/cloudsqls/shipify-billing-production/client?q=SELECT%20charges.label_id%2C%20charge_items.*%0AFROM%20adjustment_event_charge_items%20as%20charge_items%0AJOIN%20adjustment_event_charges%20as%20charges%20ON%20charges.id%20%3D%20charge_items.adjustment_event_charge_id%0AWHERE%20charges.label_id%20%3D%20161916770%0AORDER%20BY%20charge_items.amount%20desc)
```
SELECT charges.label_id, charge_items.*
FROM adjustment_event_charge_items as charge_items
JOIN adjustment_event_charges as charges ON charges.id = charge_items.adjustment_event_charge_id
WHERE charges.label_id = 161916770
ORDER BY charge_items.amount desc
```