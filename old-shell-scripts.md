Saving before formatting:

```shell
#!/bin/bash
#
# Watering system start script

java -jar rpi_rf-webthing-0.0.1-SNAPSHOT.jar \
	-h "odin.sweetnothingsbakery.biz" \
	-p 8899 \
	-u "urn:coldharbor-rjs:jsampson:ws" \
	-n "Watering System" \
	-d "Patio watering system" \
	-t 17 \
	-1 3436612 \
	-0 3436620
```

```shell
#!/bin/bash
#
# Fountain start script

java -Dorg.slf4j.simpleLogger.defaultLogLevel=info -jar rpi_rf-webthing-0.0.1-SNAPSHOT.jar \
	-h "odin.sweetnothingsbakery.biz" \
	-p 8999 \
	-u "urn:coldharbor-rjs:jsampson:fo" \
	-n Fountain \
	-d "Patio fountain" \
	-t 17 \
	-1 3436609 \
	-0 3436611
```