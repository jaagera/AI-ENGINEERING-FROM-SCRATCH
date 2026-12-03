> A deployed model fails without an error message. It keeps returning scores while the world moves away from its training data, and only monitoring shows the gap.

* What to monitor
Monitor four layers. The first three give early warnings. Only the fourth measures correctness, and it arrives late.

*** Alert thresholds and false alarms

Each test has a false-alarm rate alpha when nothing changed. Monitoring runs many tests. With 50 features checked every hour at alpha = 0.05, you expect about 60 false alarms per day when nothing changed. People stop reading alerts long before that.

*** Four rules keep the alert rate useful:

    1. Correct for multiple tests. The Bonferroni correction divides alpha by the number of tests. The demo uses a family alpha of 0.01 over two tests, so each test uses 0.005.
    2. Require an effect size. Alert only when PSI, D, or Cramér's V also passes a threshold.
    3. Require persistence. Alert only after k consecutive drift windows. The demo uses k = 2.
    3. Separate warnings from alerts. A warning goes to a dashboard. An alert goes to a person.



*** Retraining triggers ***

There are three common triggers for retraining:

    - Schedule. Retrain every week or month. This is simple, but it retrains when nothing changed and waits when something did.
    - Drift. Retrain when input drift on important features stays above the threshold.
    - Performance. Retrain when an outcome metric drops below the reference value minus a tolerance.

*** Monitoring libraries. Several open-source libraries package these tests with reports and dashboards: ***

    1. Evidently picks a drift test per column. For a reference with 1000 rows or fewer, it uses the KS test for numeric columns and the chi-square test for categorical columns. For larger data, it uses the Wasserstein distance and the Jensen-Shannon divergence with a threshold of 0.1. PSI is one of the other methods that you can select.
    2. NannyML estimates model performance before labels arrive. Its Confidence-based Performance Estimation (CBPE) uses the model's predicted probabilities, which must be well calibrated. The NannyML documentation states that CBPE handles covariate shift but does not cope with concept drift. The demo stream shows why: only labels revealed the concept drift.
    3. TensorFlow Data Validation compares consecutive spans of data. It uses the L-infinity distance for categorical features and an approximate Jensen-Shannon divergence for numeric features. It also compares training data with serving data, which the feature store lesson covers.

