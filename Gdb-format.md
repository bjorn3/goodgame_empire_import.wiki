# Gdb format

Some fields are hidden

## gpi
User details
```json
{
    "PID": player id
    "PN": "username",
    "E": "email-address"
}
```
## gcl
Own castles
```json
{
    "PID": player id
    "C": [
        {
            "KID": some number,
            "AI": [
                { "AI": [number, X, Y, castle id, player id, numX5, "castle name", numX7] }
            ]
        }
    ]
}
```
With
* kid = 0: grass
* kid = 1: sand
* kid = 2: ice
* kid = 3: fire
* kid = 4: special event????

## ain
Own alliance
```json
{ "A": {
    "AID": alliance id,
    "N": "alliance name",
    "D": "alliance description",
    "A": "alliance notice",
    "M": [ // members
        {
            "OID": player id
            "N": "member name",
            "AN": "alliance name",
            "AP": [ // castles
                [ num, castle id, X, Y, num ]
            ],
            "VP": [ // outposts
                [ numX2, castle id, X, Y, num ]
            ]
        }
    ],
    "ADL":[ // diplomacy
        { "AID": "alliance id", "AN": "alliance name", "AS": number", "AC": number
    ]
} }
```
With
* ADL.AS = 0: war
* ADL.AS = 1: don't attack
* ADL.AS = 2: alliance's with Pact
* ADL.AC = 1: accepted
* ADL.AC = 0: not yet accepted