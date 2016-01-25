#Debugging react mounting issues

**Explanation of how Can-powered Server Side Rendering (ssr) works:** During server side rendering, individual components load and re-render themselves asynchronously. When all of the async tasks are complete, a snapshot of the DOM is taken, a checksum (hash) is generated from the rendered source code and appended to the wrapping DOM node, and the HTML is flushed to the browser. All data which was loaded asynchronously on the server **must be immediately and synchronously available during initial render on the client**. This point cannot be stressed enough. If you use [can-connect](https://github.com/canjs/can-connect) with the inline cache behavior, most of this work will be done for you. 

##Errors, causes, and solutions

> You're trying to render a component to the document using server rendering but the checksum was invalid...

This _[dreadful]_ error is caused when content rendered on the server does not match content rendered in the browser. When content is rendered in the browser and React sees a checksum on the node to which it is mounting, React will attempt to reuse the existing HTML by generating a checksum of the client-side (in-memory) rendered component and compare that to the one generated on the server. If there is a mismatch, you will see this error.

###Common causes and solutions:

- **The _final_ app state from the server does not match the _initial_ app state on the client.**  
    - Make sure you are rendering the exact same state on the server as in the browser. Add data loaded asynchronously on the server must be immediately and synchronously available on the client.
    - Make sure you are not not conditionally rendering content based on information which is not available on the server such as screen size/resolution. SSR'd content must be fully responsive, meaning you cannot render different views for mobile vs. tablet or desktop.
- **Randomly generated content mis-mismatch**  
    - Often times a unique ID will be generated for things like form fields and their corresponding labels. You cannot use Math.random() or UUID variants to do this. Instead, can-react components come with a `getUniqueId` method for generating deterministic IDs which are guaranteed to be unique within the entire page.