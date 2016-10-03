DrawML Object Code Specification
====================================

Object Code
--------------------------
| Name                                | code type  | task type                  | return    |
| ----------------------------------  |:----------:| -------------------------- | --------  |
| data preprocessing                  | default    | data processing task       |           |
| convolution neural network          | train      | tensorflow task            |           |
| linear regression                   | train      | tensorflow task            |           |
| logistic regression                 | train      | tensorflow task            |           |
| neural network                      | train      | tensorflow task            |           |
| polynomial regression               | train      | tensorflow task            |           |
| recurrent neural network            | train      | tensorflow task            |           |
| softmax regression                  | train      | tensorflow task            |           |
| convolution neural network          | test       | tensorflow task            |           |
| linear regression                   | test       | tensorflow task            |           |
| logistic regression                 | test       | tensorflow task            |           |
| neural network                      | test       | tensorflow task            |           |
| polynomial regression               | test       | tensorflow task            |           |
| recurrent neural network            | test       | tensorflow task            |           |
| softmax regression                  | test       | tensorflow task            |           |


Task Type
------------------
| Name                                | system arguments           | return    |
| ----------------------------------  | -------------------------- | --------  |
| data proprocessing task             | num_of_inputfile(N), input_file_path1, ... , input_file_pathN, output_file_path          |      |
| tensorflow task                     | input_file_path, session_path, output_file_path |           |