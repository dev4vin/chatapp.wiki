```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import * as serviceWorker from './serviceWorker';
import ChatNet from './ChatNet';
import { Provider } from 'react-redux';
import DevTools from './components/DevTools';
import configureStore from './services/redux/store/configureStore';

ReactDOM.render(
    <Provider store={configureStore({})}>
        <div style={{ height: '100%' }}>
            <ChatNet />
            {process.env.NODE_ENV !== 'production' && <DevTools />}
        </div>
    </Provider>,
    document.getElementById('root'));

// If you want your app to work offline and load faster, you can change
// unregister() to register() below. Note this comes with some pitfalls.
// Learn more about service workers: http://bit.ly/CRA-PWA
serviceWorker.unregister();

```
