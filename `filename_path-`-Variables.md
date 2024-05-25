The following is an explanation of supported variables in `filename_prefix` fields for Image nodes in this project, and which of them is supported by which Save Image nodes.

&#x2705; = Supported  
&#x274C; = Unsupported

| String        | Description                                         | Save Image | Save Image (Advanced) | 
| ------------- | --------------------------------------------------- | ---------- | --------------------- |
| `%batch_num%` | Batch number                                        | &#x2705;   | &#x274C;              | 
| `%counter`    | The counter value.                                  | &#x274C;   | &#x2705;              | 
| `%date`       | Datestamp in `YYYY-mm-dd` format (ex. `2024-05-25`) | &#x274C;   | &#x2705;              | 
| `%time`       | Timestamp per `time_format`                         | &#x2705;   | &#x2705;              | 
| `%model`      | The model name/filename.                            | &#x274C;   | &#x2705;              | 
| `%seed`       | The seed value.                                     | &#x274C;   | &#x2705;              | 
