import {check, sleep} from "k6";
import {
    Writer,
    Reader,
    Connection,
    SCHEMA_TYPE_STRING,
} from "k6/x/kafka";

const brokers = ["localhost:9092"];
const writeTopic = "write-test";
const readTopic = "read-test";

const writer = new Writer({brokers, topic: writeTopic, autoCreateTopic: true});
const reader = new Reader({
    brokers,
    topic: readTopic,
    groupId: `k6-reader-${__VU}`,
});

export const options = {
    vus: 1,
    iterations: 3,
};

export default function () {
    let received = null;
    writer.produce({
        messages: [{key: "key" + uuidv4(), value: fillJson(130, "USBC")}],
    });

    const deadline = Date.now() + 2000;
    while (Date.now() < deadline && !received) {

        try {
            const messages = reader.consume({
                limit: 1,
                maxWait: 500,
            });

            for (const msg of messages) {
                received = msg;
                const keyStr = bytesToString(msg.key);
                const valueStr = bytesToString(msg.value);
                console.log(`offset=${msg.offset} partition=${msg.partition} key=${keyStr} value=${valueStr}`);
            }

            if (!received) {
                sleep(0.1);
            }

        } catch (err) {
            console.warn(`Consume timeout/error: ${err}`);
        }
    }
}

export function teardown() {
    writer.close();
    reader.close();
}

function bytesToString(bytes) {
    if (typeof bytes === "string") return bytes;
    if (!bytes) return "";
    return String.fromCharCode.apply(null, bytes);
}

function fillJson(id, date) {
    const buildTemplate = (userId, date) => `{
    "id": ${userId},
    "date": ${date},
    "name": "Alex Rivera",
    "active": true,
    "score": null,
    "roles": ["editor", "reviewer"],
    "profile": {
      "email": "alex@example.com",
      "country": {
        "id": 123,
      }
    }
  }`;

    return buildTemplate(id, date);
}

function uuidv4() {
    return "10000000-1000-4000-8000-100000000000".replace(/[018]/g, c =>
        (+c ^ crypto.getRandomValues(new Uint8Array(1))[0] & 15 >> +c / 4).toString(16)
    );
}
