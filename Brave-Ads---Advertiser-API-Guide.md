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

_2. Download reports for a given campaign id in CSV format_

```
headers = {
    'authorization': 'Bearer *** API Access Token ***',
    'content-type': 'application/json',
}

GET https://ads-serve.brave.com/v1/report/campaign/csv/:campaignId
```

---

_3. Reporting currently contains the following fields:_

```Day/Hour	Advertiser Name	Campaign Name	Creative Instance ID	Creative Title	Creative Body	Creative URL	View Counts	Click Counts	Dismissed Counts	Landed Counts	Conversion Counts	OS	Segments```


