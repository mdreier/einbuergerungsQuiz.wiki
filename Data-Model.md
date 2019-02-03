The questions are stored in a JSON file in the app. The data model is as follows:

```json
{
    "date": "2017-03-19T00:00:00.000+01",
    "global": [
        {
            "question": "In Deutschland dürfen Menschen offen etwas gegen die Regierung sagen, weil ...",
            "answers": [{
                    "text": "hier Religionsfreiheit gilt.",
                    "correct": false
                },
                {
                    "text": "die Menschen Steuern zahlen.",
                    "correct": false
                },
                {
                    "text": "die Menschen das Wahlrecht haben.",
                    "correct": false
                },
                {
                    "text": "hier Meinungsfreiheit gilt.",
                    "correct": true
                }
            ]
        },
        {
            "question": "",
            "answers": [{
                    "text": "",
                    "correct": false
                },
                {
                    "text": "",
                    "correct": false
                },
                {
                    "text": "",
                    "correct": false
                },
                {
                    "text": "",
                    "correct": true
                }
            ]
        }
    ],

    "bw": [
        {
        "number": 1,
        "question": "Welches Wappen gehört zum Land Baden-Württemberg?",
        "image": "bw1.png",
        "answers": [{
                "text": "1",
                "correct": true
            },
            {
                "text": "2",
                "correct": false
            },
            {
                "text": "3",
                "correct": false
            },
            {
                "text": "4",
                "correct": false
            }
        ]
    }
    ],
    "states": [{
            "key": "bw",
            "name": "Baden-Württemberg"
        },
        {
            "key": "de",
            "name": "Nur Deutschland-Fragen"
        }
    ]
}
```

Global fields:

* *date*: Date of publishing of the questions
* *global*: Global questions
* *bw*, *he*, ...: State-specific questions
* *states*: List of available states. Key "de" for quiz without state-specific questions

Question format:

* *number*: Number of the question in the official question catalog (not for the global catalog)
* *question*: Question text
* *answers*: Array of answer objects
  * *text*: Answer text
  * *correct*: Index of the correct answer
* *image*: File name of the image associated with the question in the `data` folder