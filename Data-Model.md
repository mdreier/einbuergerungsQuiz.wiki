The questions are stored in a JSON file in the app. The data model is as follows:

```json
{
    "date": "2017-03-19T00:00:00.000+01",
    "global": [
        {
            "number": 1,
            "question": "In Deutschland dürfen Menschen offen etwas gegen die Regierung sagen, weil ...",
            "answers": [
                "hier Religionsfreiheit gilt.",
                "die Menschen Steuern zahlen.",
                "die Menschen das Wahlrecht haben.",
                "hier Meinungsfreiheit gilt."
            ],
            "correct": 3
        },
        {
            "number": 2,
            "question": "",
            "answers": [
                "",
                "",
                "",
                ""
            ],
            "correct": 3
        }
    ],

    "bw": [
        {
            "number": 1,
            "question": "Welches Wappen gehört zum Land Baden-Württemberg?",
            "image": "bw1.png",
            "answers": [
                "1",
                "2",
                "3",
                "4"
            ],
            "correct": 0
        }
    ]
}
```

Global fields:

* *date*: Date of publishing of the questions
* *global*: Global questions
* *bw*, *he*, ...: State-specific questions

Question format:

* *number*: Number of the question in the official question catalog
* *question*: Question text
* *answers*: Array of answer texts
* *correct*: Index of the correct answer
* *image*: File name of the image associated with the question in the `img` folder