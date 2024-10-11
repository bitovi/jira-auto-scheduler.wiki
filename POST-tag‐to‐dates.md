The `https://auto-scheduler.bitovi-jira.com/tag-to-dates` endpoint takes a string tag and returns date information about it.

Example POST body:

```json
{
  "tag": "my-tag-25.Q2.T1"
}
```

Example response:

```json
{
  "isoDate": "2025-04-01T05:00:00.000Z",
  "isoDay": "2025-04-01"
}
```




## Required Params

- __tag__ `String` - A string value that ends in `YY.QQ` or `YY.QQ.TT`. 

Examples:

- `foo-25.Q1` represents Q1 2025.  
- `foo-25.Q1.T2` represents the second half of Q1 2025.


## Return values

- __isoDate__ `ISODATETIME` - An ISO date time string
- __isoDay__ `ISODATE` - A ISO date string

