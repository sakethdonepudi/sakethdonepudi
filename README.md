<picture>
  <source media="(max-width: 700px)" srcset="./assets/saketh-mobile.svg">
  <img src="./assets/saketh.svg" width="100%" alt="Saketh Donepudi · Data Analyst · Applied Machine Learning">
</picture>

I study where machine learning models go wrong and build tools to inspect their predictions.

### Datafirst · Predictive maintenance

On 2,000 synthetic test records, always predicting “no failure” gave **96.6% accuracy** and missed all 68 failures. I tuned a random forest’s alert threshold on training data, then compared both settings on the same test set.

<picture>
  <source media="(max-width: 700px)" srcset="./assets/thresholds-mobile.svg">
  <img src="./assets/thresholds.svg" width="100%" alt="At 0.50, the model caught 31 of 68 failures with 2 false alarms. At 0.29, it caught 48 with 15 false alarms.">
</picture>

Lowering the threshold caught **17 more failures** at the cost of **13 more false alarms**.

### Other projects

**Aegis** · Built a tool that checks AI-generated claims against source documents and highlights the supporting or conflicting passages. It scored **0.678 macro F1** on 100 SciFact claims.

**Kyvera** · Built a verifier that tells which Bitcoin Cash wallet is still authorized when a Nostr user switches wallets.

**Tools** · Python, SQL, pandas, scikit-learn, FastAPI, TypeScript, React

[Connect on LinkedIn](https://www.linkedin.com/in/saketh-donepudi-b8a634214/)
