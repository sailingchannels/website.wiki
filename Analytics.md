## Subscriber/Views distribution

```
mongoexport --csv -d sailing-channels -c channels -q '{}' -f "subscribers","views" -o export.csv
```