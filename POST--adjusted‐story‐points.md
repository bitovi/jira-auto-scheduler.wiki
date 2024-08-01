The `https://auto-scheduler.bitovi-jira.com/adjusted‐story‐points` endpoint takes a "median estimate" and "confidence" and returns how much the estimate should be adjusted to account for risk.

Example POST body:

```json
{
  "storyPointsMedian": 10,
  "storyPointsConfidence": 20
}
```

Example response:

```json
{
  "adjustedStoryPoints": 26.44653598619911,
  "extraStoryPoints": 16.44653598619911,
  "roundedExtraStoryPoints": 16,
  "roundedAdjustedStoryPoints": 26
}
```




## Required Params

- __storyPointsMedian__ `Number` - The median number of story points. Needs to be 0 or higher.
- __storyPointsConfidence__ `Number` - The confidence on the median estimate. Needs to be between 0 and 100 inclusive.

## Optional Parameters 
- __riskThreshold__ `Number` - The percentage of outcomes you want the `adjustedStoryPoints` to account for.  Defaults to 80%.

## Return values

- __adjustedStoryPoints__ `Number` - A floating point number of adjusted story points. 
- __extraStoryPoints__ `Number` - A floating point number of the extra points added.
- __roundedExtraStoryPoints__ `Number` - The rounded number of points added.
- __roundedAdjustedStoryPoints__ `Number` - The rounded adjusted story points.
