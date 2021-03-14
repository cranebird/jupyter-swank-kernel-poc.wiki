Welcome to the jupyter-swank-kernel-poc wiki!

## handle-execute-request in Common Lisp Jupyter Kernel

| Stream | Is Standard Stream? | Evaluate Environment |
----|----|---- 
| ```*query-io*``` | t | new ```stdin-stream``` |
| ```*standard-output*``` | t | new ```iopub-stream``` |
| ```*standard-input*``` | t | ```*query-io*``` |
| ```*error-output*``` | t | new ```iopub-stream``` |
| ```*debug-io*``` | t | ```*standard-output*``` |
| ```*trace-output*``` | t | ```*standard-output*``` |
| ```*page-output*``` | nil | new ```string-output-stream``` |