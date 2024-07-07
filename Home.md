## Automated Drone Image Processing with NodeODM

This system automates the processing of drone imagery using NodeODM. It monitors a directory, submits new images for processing on NodeODM, and automatically downloads the results.

**Author:** [Your Name]
**Version:** 1.0
**Contact:** [Your Email]

### Installation

1. **Requirements:**
   * Python 3.x
   * NodeODM installed and configured
   * `pynodeodm` library (install with `pip install pynodeodm`)

2. **Configuration:**
   * Create a configuration file `config.yaml` with NodeODM access information (host, port, token).
   * Define the directory to be monitored and the destination directory for results.

### Usage Tutorial

1. **Start Monitoring:**
   * Run the script `drone_processing.py`.
   * The script will start an infinite loop, monitoring the specified directory.

2. **Add Images:**
   * Place drone images in the monitored directory.
   * The script will automatically detect new images.

3. **NodeODM Processing:**
   * The script will submit the images to NodeODM for processing.
   * You can track task progress in the NodeODM dashboard.

4. **Download Results:**
   * When processing is complete, the script will download the results to the destination directory.

### Code Structure

* `config.yaml`: Configuration file.
* `drone_processing.py`: Main script.
* `process_task.py`: Functions for interacting with NodeODM.
* `utils.py`: Utility functions.

### Main Functions

* `is_valid_dir(output_dir)`: Checks if the output directory is valid.
* `process_new_files(node, new_files)`: Processes new images found in the directory.
* `download_assets(task, completed, destination, dn)`: Downloads the results.

### Example Usage

```bash
python drone_processing.py
```

### Notes

* Make sure NodeODM is running correctly before executing the script.
* Check the logs to track progress and identify potential errors.
* Customize the configuration file according to your needs.

### License

This project is licensed under the MIT License. See the `LICENSE` file for details.
