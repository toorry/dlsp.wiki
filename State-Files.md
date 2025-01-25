# Scene

    {
        "type" : "dlspScene",
        "dlspSceneVersion" : "0.1",

        "inputsMono" : [
            {
                "number" : 1,
                "name" : "Guitar",
                "gain" : 4,
                "azim" : 0.5,
                "elev" : 0.1,
                "dist" : 3.5,
                "mute" : 1,
                "volume" : 0.987654
            },
            {
                ...
            }
        ],

        "decoders" : [
            {
                "number" : 1,
                "name" : "Main",
                "type" : "circle",
                "radius" : 7.41,
                "speakersAmount" : 8,
                "speakerDirections" : [
                    0.525, 1.4, 2.1, 2.8, -2.8, -2.1, -1.4, -0.525
                ]
                "mute" : 0
            },
            {
                "number" : 2,
                "name" : "Phones",
                "type" : "binaural",
                "mute" : 1
            }
        ]
    }

