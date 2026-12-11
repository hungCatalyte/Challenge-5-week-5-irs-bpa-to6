# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in

One return, sent as `dataframe_split` with these twelve columns in this order. All twelve are required (each is a double); leaving any one out gets a bad request.

1. `filing_status`
2. `wages_amt`
3. `taxable_interest_amt`
4. `other_income_amt`
5. `total_income`
6. `agi_amt`
7. `deduction_amt`
8. `deduction_missing`
9. `total_tax_amt`
10. `withholding_amt`
11. `tax_to_agi`
12. `deduction_to_agi`

The call also sends the token as `Authorization: Bearer <token>` and waits at most `TIMEOUT_SECONDS` (30 seconds).

## Back on success

Status code 200. The score is the first value under `predictions` in the JSON response (`predictions[0]`): `yes` or `no`, a relative risk indicator for ordering cases, never a finding.

## Back on failure

`get_score` returns `no score now` (the constant `NO_SCORE`) and never raises, so the case page does not hang or show an error:

* Refused call: status 401 or 403 (for example a wrong or missing token).
* Bad request: status 400 or another 4xx (for example a required field left out).
* No answer in time: no status code; the call times out after `TIMEOUT_SECONDS` and `requests.exceptions.Timeout` is caught.
