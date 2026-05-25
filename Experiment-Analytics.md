The **`ExperimentAnalytics`** class serves as a container for all valid sessions associated with a given experiment. It is populated during the initial preparation phase by loading each `.xdf` file from disk using the file paths specified in the experiment’s JSON configuration. For every `.xdf` file, a corresponding **`SessionAnalytics`** object is created and stored in a dictionary, keyed by the anonymised participant/session identifier.

Once all session files have been loaded, the data undergoes a two‑stage validation and cleanup process.

---

## 1. Session Validation (Filters)

Filters are applied to ensure that each session meets the required criteria. These filters interrogate the session data and enforce specific conditions. For example:

- A valid `.xdf` file must contain both the **"Marker"** and **"PPG_GRN"** streams.
- The **"Marker"** stream must include specific markers, such as **"Block A Start"**.

Any session that fails to meet these requirements is removed from the dataset, ensuring that only complete and reliable recordings proceed to analysis.

---

## 2. Stream Cleanup

After validation, a second cleanup stage is performed to reduce memory usage. All non‑essential streams are removed from each session, leaving only the streams explicitly defined as required in the experiment’s JSON configuration. This ensures that subsequent analysis operates only on relevant data.
