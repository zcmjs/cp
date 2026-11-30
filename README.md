import { check, sleep } from "k6";
import {
    Writer,
    Reader,
    Connection,
    SchemaRegistry,
    SCHEMA_TYPE_STRING,
} from "k6/x/kafka";

const brokers = ["localhost:9092"];
const writeTopic = "write-test";
const readTopic = "read-test";

const writer = new Writer({ brokers, topic: writeTopic, autoCreateTopic: true });
const reader = new Reader({
    brokers,
    topic: readTopic,
    groupId: `k6-reader-${__VU}`,
});

const connection = new Connection({
    address: brokers[0],
});

const schemaRegistry = new SchemaRegistry();

export const options = {
    vus: 1,
    iterations: 1,
};

export default function () {
    writer.produce({
        messages: [{ key: "key", value: fillJson(123, "USA") }],
    });

    const messages = reader.consume({ limit: 10 });
    console.log(messages);
}

export function teardown() {
    writer.close();
    reader.close();
    connection.close();
}

function fillJson(id, countryName) {
    const buildTemplate = (userId, country) => `{
    "id": ${userId},
    "name": "Alex Rivera",
    "active": true,
    "score": null,
    "roles": ["editor", "reviewer"],
    "profile": {
      "email": "alex@example.com",
      "country": {
        "id": 123,
        "name": "${country}"
      }
    }
  }`;

    return buildTemplate(id, countryName);
}



// import { check, sleep } from "k6";
// import {
//     Writer,
//     Reader,
//     Connection,
//     SchemaRegistry,
//     SCHEMA_TYPE_STRING,
// } from "k6/x/kafka";
//
// const brokers = ["localhost:9092"];
// const writeTopic = "write-test";
// const readTopic = "read-test";
//
// const writer = new Writer({
//     brokers,
//     topic: writeTopic,
// });
//
// const reader = new Reader({
//     brokers,
//     topic: readTopic,
//     groupId: `k6-reader-${__VU}`,
// });
//
// const connection = new Connection({
//     address: brokers[0],
// });
//
// const schemaRegistry = new SchemaRegistry();
//
// export const options = {
//     vus: 1,
//     iterations: 1,
// };
//
// export default function () {
//     const correlationId = `${__VU}-${__ITER}-${Date.now()}`;
//
//     const payload = {
//         id: correlationId,
//         action: "ping",
//         timestamp: new Date().toISOString(),
//     };
//
//     // 1. Zapis JSON-a do topica write-test
//     writer.produce({
//         messages: [
//             {
//                 key: schemaRegistry.serialize({
//                     data: correlationId,
//                     schemaType: SCHEMA_TYPE_STRING,
//                 }),
//                 value: schemaRegistry.serialize({
//                     data: JSON.stringify(payload),
//                     schemaType: SCHEMA_TYPE_STRING,
//                 }),
//                 headers: {
//                     "x-correlation-id": correlationId,
//                 },
//             },
//         ],
//     });
//
//     // 2. Odczyt z topica read-test (z prostym oczekiwaniem na pasującą wiadomość)
//     let received = null;
//     const deadline = Date.now() + 5000; // max 5s oczekiwania
//
//     while (Date.now() < deadline && !received) {
//         const messages = reader.consume({
//             limit: 10,
//             maxWait: 500,
//         });
//
//         for (const msg of messages) {
//             const rawValue = schemaRegistry.deserialize({
//                 data: msg.value,
//                 schemaType: SCHEMA_TYPE_STRING,
//             });
//
//             try {
//                 const parsed = JSON.parse(rawValue);
//                 if (parsed.id === correlationId) {
//                     received = parsed;
//                     break;
//                 }
//             } catch (_) {
//                 // ignoruj wiadomości niebędące poprawnym JSON-em
//             }
//         }
//
//         if (!received) {
//             sleep(0.1);
//         }
//     }
//
//     check(received, {
//         "odczytano wiadomość z read-test": (msg) => msg !== null,
//         "zgadza się id korelacji": (msg) => msg && msg.id === correlationId,
//     });
// }
