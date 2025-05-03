# Task 1: Weights for each objective
weights = {
    "security": 8,
    "user-friendly": 9,
    "features": 5,
    "affordability": 7,
    "material sustainability": 6
}

# Task 2: Pugh chart using symbolic scores
score_values = {
    "++": 2,
    "+": 1,
    "0": 0,
    "-": -1,
    "--": -2,
    "DATUM": 0  # DATUM treated as 0
}

pugh_chart = {
    "Design 1": {
        "security": "+",
        "user-friendly": "+",
        "features": "+",
        "affordability": "-",
        "material sustainability": "-"
    },
    "Design 2": {
        "security": "DATUM",
        "user-friendly": "-",
        "features": "+",
        "affordability": "0",
        "material sustainability": "+"
    },
    "Design 3": {
        "security": "-",
        "user-friendly": "-",
        "features": "0",
        "affordability": "+",
        "material sustainability": "0"
    },
    "Design 4": {
        "security": "++",
        "user-friendly": "+",
        "features": "++",
        "affordability": "+",
        "material sustainability": "+"
    }
}

# Task 3: Justifications for each score
justifications = {
    "Design 1": {
        "security": "It is better than datum",
        "user-friendly": "It is better than datum",
        "features": "It is better than datum",
        "affordability": "It is less efficient than datum",
        "material sustainability": "It is less efficient than datum"
    },
    "Design 2": {
        "security": "Datum",
        "user-friendly": "It is less efficient than datum",
        "features": "It is better than datum",
        "affordability": "Datum",
        "material sustainability":