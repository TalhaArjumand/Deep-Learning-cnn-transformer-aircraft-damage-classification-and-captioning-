# Dataset Notes

The project notebook downloads an aircraft damage dataset and organizes it into:

- `train/`
- `valid/`
- `test/`

Each split contains two classes:

- `dent`
- `crack`

This structure is used directly with `flow_from_directory`.
