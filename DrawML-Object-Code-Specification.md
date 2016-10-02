# DrawML Object Code Specification

| Name                                | type       | system arguments           | return    |
| ----------------------------------  |:----------:| -------------------------- | --------  |
| data preprocessing                  | default    | num_of_inputfile(N), input_file_path1, ... , input_file_pathN, output_file_path          |      |
| convolution neural network          | train      | input_file_path, output_session_path |           |
| linear regression                   | train      | input_file_path, output_session_path |           |
| logistic regression                 | train      | input_file_path, output_session_path |           |
| neural network                      | train      | input_file_path, output_session_path |           |
| polynomial regression               | train      | input_file_path, output_session_path |           |
| recurrent neural network            | train      | input_file_path, output_session_path |           |
| softmax regression                  | train      | input_file_path, output_session_path |           |
| convolution neural network          | test       | input_file_path, output_session_path |           |
| linear regression                   | test       | input_file_path, output_session_path |           |
| logistic regression                 | test       | input_file_path, output_session_path |           |
| neural network                      | test       | input_file_path, output_session_path |           |
| polynomial regression               | test       | input_file_path, output_session_path |           |
| recurrent neural network            | test       | input_file_path, output_session_path |           |
| softmax regression                  | test       | input_file_path, output_session_path |           |
