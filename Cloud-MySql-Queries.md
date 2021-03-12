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