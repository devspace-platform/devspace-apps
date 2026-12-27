RD := ../../system/kubernetes-cluster-rd/cozyrds/kubernetes-cluster.yaml

generate:
	cozyvalues-gen -v values.yaml -s values.schema.json
	SCHEMA="$$(jq -c . values.schema.json)" \
	ICON="$$(base64 < logos/kubernetes-cluster.svg | tr -d '\n')" \
	KEYS="$$(yq -o=json . values.yaml | jq -c --slurpfile schema values.schema.json '[["apiVersion"],["appVersion"],["kind"],["metadata"],["metadata","name"]] + [paths | select(all(type == "string")) | select([.[] | "properties", .] as $$path | $$schema[0] | getpath($$path)) | ["spec"] + .]')" \
	yq -i '.spec.application.openAPISchema = strenv(SCHEMA) | .spec.dashboard.icon = strenv(ICON) | .spec.dashboard.keysOrder = env(KEYS)' $(RD)

test:
	helm unittest .
