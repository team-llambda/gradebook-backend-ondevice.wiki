## Header Declaration
```ts
getGradebook(reportingPeriodIndex?: number): Promise<Gradebook>
```

### `reportingPeriodIndex` argument info
In a `Gradebook` instance, there is a set of `ReportingPeriod[]`. Use the `ReportingPeriod.index` property as the argument in `getGradebook(:_)`.

If you are unsure about the index (e.g. this is your first time getting gradebook info), use `null`.

**Do not assume the index values for everyone is the same.**