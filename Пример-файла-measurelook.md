Welcome to the measurelook wiki!

Пример файла:

	{
		"meta": {
			"max": 60000,
			"min": 20000,
			"step": 20000,
			"repeatNum": 1,
			"description": "Время сортировки массива в браузере"
		},
		"constantParams": [
			{
				"name": "number upperBoundary",
				"units": "float number",
				"value": 1
			},
			{
				"name": "number lowerBoundary",
				"units": "float number",
				"value": 0
			}
		],
		"changedParams": [
			{
				"name": "arraySize",
				"units": "natural number"
			}
		],
		"measuredParams": [
			{
				"name": "duration_defaultSort",
				"units": "millis"
			}
		],
		"measures": {
			"20000_0": {
				"measureKey": "20000_0",
				"passId": 0,
				"arraySize": 20000,
				"raw": {
					"defaultSort": {
						"start": 2355.42,
						"end": 2387.67
					}
				},
				"duration_defaultSort": 32.25
			},
			"40000_0": {
				"measureKey": "40000_0",
				"passId": 0,
				"arraySize": 40000,
				"raw": {
					"defaultSort": {
						"start": 2490.08,
						"end": 2526.035
					}
				},
				"duration_defaultSort": 35.95499999999993
			},
			"60000_0": {
				"measureKey": "60000_0",
				"passId": 0,
				"arraySize": 60000,
				"raw": {
					"defaultSort": {
						"start": 2700.525,
						"end": 2754.65
					}
				},
				"duration_defaultSort": 54.125
			},
		},
		"version": "0.1.0"
	}