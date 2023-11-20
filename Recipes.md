# Using Rofi As A Menu

# Toggle Auto Scaling Via CLI

[@alex-courtis](https://github.com/alex-courtis)

The following script will test whether auto scaling is enabled and toggle it.

Will be unnecessary following [Feature: toggles](https://github.com/alex-courtis/way-displays/issues/121)

Requires [yq](https://github.com/mikefarah/yq)

```sh
#!/bin/sh

# is auto scale enabled?
way-displays -y -g | \
	yq -e "select(.CFG.AUTO_SCALE)" \
	> /dev/null 2>&1

# RC 0 indicates true
if [ ${?} -eq 0 ]; then
	NEW_STATE="OFF"
else
	NEW_STATE="ON"
fi

# execute
way-displays -s AUTO_SCALE "${NEW_STATE}"
```

