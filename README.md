Methology:
Input Collection
The user uploads a CSV file containing alternatives and criteria values. The user also provides weights, impacts, and an email address through a web interface.

Data Processing
The uploaded CSV file is read and the decision matrix is extracted. Weights and impacts are parsed from user input.

Normalization
The decision matrix is normalized using vector normalization to remove scale differences among criteria.

Weighted Normalized Matrix
The normalized values are multiplied by their respective weights to reflect the importance of each criterion.

Ideal Best and Worst Determination
Based on impacts (+/−), ideal best and ideal worst solutions are identified.

Distance Calculation
Euclidean distances of each alternative from the ideal best and ideal worst solutions are computed.

TOPSIS Score and Ranking
TOPSIS scores are calculated and alternatives are ranked accordingly.

Result Generation and Delivery
The final scores and ranks are saved into a CSV file and sent to the user via email.

Result Graph:
<img width="562" height="455" alt="image" src="https://github.com/user-attachments/assets/28baf3c3-8396-4479-8ccc-c1673ee91976" />
