SmartTicket: ML-Based Support Ticket Prioritization

Customer support teams often receive thousands of support tickets daily, ranging from minor issues to critical outages.
- Manual prioritization is slow and error-prone.
- High-priority tickets may get delayed, leading to poor customer satisfaction and revenue loss.
- Teams need a way to automatically triage tickets and focus on the most urgent ones first.

This project builds a machine learning pipeline to automatically predict the priority of support tickets (Low, Medium, High).
- Evaluated multiple classifiers (Logistic Regression, Decision Tree, Random Forest, KNN, SVM) using accuracy, precision, recall, and F1-score.
- Achieved 93.31% test accuracy with Random Forest after hyperparameter tuning.
- Automates ticket triaging, enabling support teams to resolve critical issues faster and improve operational efficiency.
- Conceptually similar to multilevel queue scheduling in operating systems, but instead of static rules, the ML model dynamically learns from historical data to assign priority.
