### Advertiser API Guide 

##### Accessing campaign stats through the ads API: 

---

_1. First acquire an API access token with your Brave Ads account credentials:_

```
curl --request POST \
  --url https://ads-serve.brave.com/v1/auth/token \
  --header 'Content-Type: application/json' \
  --data '{
	"email": "<EMAIL>",
	"password": "<PASSWORD>"
}'
```

---

_2. Retrieve list of Campaigns:_
Your Brave Account Manager can provide you with your Advertiser ID.

```
curl --request POST \
  --url https://ads-serve.brave.com/graphql \
  --header 'Authorization: Bearer <ACCESS_TOKEN>' \
  --header 'Content-Type: application/json' \
  --data '{"query":" query{   advertiser(id: \"<ADVERTISER_ID>\"){\n  campaigns{\n    name\n    id\n  }\n}}"}'
```

---

_3. Download reports for a given campaign id in CSV format_

### v1 Endpoint
```
curl --request GET --url https://ads-serve.brave.com/v1/report/campaign/csv/<CAMPAIGN_ID> \
  --header 'Authorization: Bearer <ACCESS_TOKEN>' \
  --header 'Content-Type: application/json'
```
v1 Reporting Endpoint contains the following fields:

```Day/Hour,Advertiser Name,Campaign Name,Campaign ID,Creative Set ID,Creative Set Name,Creative Instance ID,Creative Title,Creative Body,Creative URL,View Counts,Click Counts,Dismissed Counts,Landed Counts,Conversion Counts,OS,Segment```

### v2 Endpoint
```
curl --request GET --url https://ads-serve.brave.com/v2/report/campaign/csv/<CAMPAIGN_ID> \
  --header 'Authorization: Bearer <ACCESS_TOKEN>' \
  --header 'Content-Type: application/json'
```
v2 Reporting Endpoint contains the following fields:

```Day/Hour,Advertiser Name,Campaign Name,Campaign ID,Creative Set ID,Creative Set Name,Creative Instance ID,Creative Title,Creative Body,Creative URL,View Counts,Click Counts,Dismissed Counts,Landed Counts,Conversion Counts,OS```
