# Directory Extractor Notebook

This project contains `directory_extractor.ipynb`, a simple Google Colab notebook that prints a folder tree from Google Drive.

It is useful for quickly inspecting dataset structure (for example, class folders and file counts) before training or preprocessing.

## What It Does

- Mounts Google Drive in Colab.
- Walks through a target directory recursively.
- Prints folder names with indentation.
- Prints file names when a folder has a small number of files.
- Prints a summary like `... (N files)` when file count exceeds a threshold.

## Notebook File

- `directory_extractor.ipynb`

## Requirements

- A Google account with access to Google Colab.
- Files/folders stored in Google Drive.
- Python standard library (`os`) only (already available in Colab).

## Quick Start

1. Open `directory_extractor.ipynb` in Google Colab.
2. Run the cell and authorize Google Drive access when prompted.
3. Update the `folder_path` variable if needed:

```python
folder_path = '/content/drive/MyDrive/dataset'
```

4. (Optional) Change the file display threshold:

```python
print_directory_structure(folder_path, max_files=20)
```

5. Run the cell to print the directory structure.

## Notes

- If a folder contains more than `max_files`, individual file names are hidden and only the count is shown.
- The script checks whether `folder_path` exists before attempting traversal.
- To use this outside Colab, remove Drive mounting and provide a local filesystem path.

## Example Output

```text
dataset/
    violent/
        ... (1123 files)
    non_violent/
        ... (331 files)
```
