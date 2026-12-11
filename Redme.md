# Multipal container create karne ka command

for i in $(seq 1 20)
do
    PORT=$((9093 + i))
    NAME="appa-container-$i"

    if docker run -d --name "$NAME" -p "$PORT:80" appa-bday:v1; then
        echo "SUCCESS: $NAME on port $PORT"
    else
        echo "FAILED: $NAME"
    fi
done