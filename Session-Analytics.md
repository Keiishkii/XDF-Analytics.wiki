The **`SessionAnalytics`** class represents a single experimental session and provides structured access to its recorded data, metadata, and utility operations.

---

## 1. Session Creation and Data Loading

A `SessionAnalytics` instance is created using the class method:



This method uses the **pyxdf** library to load and parse the `.xdf` file.

After loading, the raw XDF streams are transformed into a more accessible internal format:

- Each stream becomes an entry in a dictionary.
- The dictionary key is the stream’s **name**.
- The value is a **DataFrame** containing:
  - `Timestamp`
  - `Value`

This structure standardises all streams and makes downstream processing consistent.

---

## 2. Timestamp Localisation

Once loaded, all stream timestamps are **normalised** so that time begins at zero.  
This can be done relative to:

- The session start time  
- A user‑provided reference timestamp  

Localising timestamps is useful for **block‑based analysis**, where events need to be aligned to the start of experimental blocks or conditions.

---

## 3. Data Interrogation Utilities

The class provides several helper methods for analysing and transforming session data.

### `get_paired_markers(start_suffix, end_suffix)`
Searches the marker stream for pairs of markers whose labels end with the specified start and end suffixes.  
Useful for identifying bracketed events such as:

- `BLOCK_START` / `BLOCK_END`
- `TRIAL_ON` / `TRIAL_OFF`

---

### `get_filtered_subset(filter_fn)`
Returns a **new `SessionAnalytics` instance** where each stream has been passed through an additional filter function.

This is useful for:

- Extracting data between timestamp boundaries  
- Removing outlier data  

---

## 4. Displaying Session Data

Two helper functions allow convenient visualisation inside a Jupyter notebook:

### `display_stream(stream_name)`
Renders the contents of a specific stream for inspection.

### `display_network_information()`
Displays metadata and sessions stream‑related information extracted from the XDF file.

These functions are intended for exploratory analysis and debugging.

---

## 📤 Exporting Data

Session data can be exported for external analysis.

### `export_stream(output_path)`
Exports all stream data into a CSV file, with each stream represented by timestamp/value columns.

### `export_network_information(output_path)`
Exports network and metadata information to a CSV file.

These exports allow visualisation and analysis from external software.

---
