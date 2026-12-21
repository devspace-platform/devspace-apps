RD := ../../system/site-gateway-rd/cozyrds/site-gateway.yaml

generate:
	cozyvalues-gen -v values.yaml -s values.schema.json
	SCHEMA="$$(jq -c . values.schema.json)" \
	ICON="$$(base64 < logos/site-gateway.svg | tr -d '\n')" \
	KEYS="$$(yq -o=json . values.yaml | jq -c '[["apiVersion"],["appVersion"],["kind"],["metadata"],["metadata","name"]] + [paths | select(all(type == "string")) | ["spec"] + .]')" \
	yq -i '.spec.application.openAPISchema = strenv(SCHEMA) | .spec.dashboard.icon = strenv(ICON) | .spec.dashboard.keysOrder = env(KEYS)' $(RD)

test:
	helm unittest .
