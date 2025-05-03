# Define the weights for each design objective
weights = {
    "security": 8,
    "user-friendly": 9,
    "features": 5,
    "affordability": 7,
    "material sustainability": 6
}

# Define the scores using symbolic representation and corresponding values
score_values = {"++": 2, "+": 1, "0": 0, "-": -1, "--": -2}

# Define the Pugh chart scores for each design
design_scores = {
    "Design 1": {
        "security": "+",
        "user-friendly": "+",
        "features": "+",
        "affordability": "-",
        "material sustainability": "-"
    },
    "Design 2": {
        "security": "0",
        "user-friendly": "-",
        "features": "+",
        "affordability": "0",
        "material sustainability": "+"
    },
    "Design 3": {
        "security": "-",
        "user-friendly": "-",
        "features": "0",
        "aff