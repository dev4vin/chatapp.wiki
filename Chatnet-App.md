```javascript
import React, { Component } from 'react';
import './App.css';
import Conversation from './components/Conversation';
import Chatroom from './components/Chatroom';
import { connect } from 'react-redux';
import CssBaseline from '@material-ui/core/CssBaseline';
import { MuiThemeProvider, createMuiTheme } from '@material-ui/core/styles';
import Account from './models/Account';
import ErrorBoundary from './components/ErrorBoundary';
import { initEnvironment } from './services/redux/actions/display';
const theme = createMuiTheme({
  palette: {
    primary: {
      // light: will be calculated from palette.primary.main,
      main: '#0d4870',
      // dark: will be calculated from palette.primary.main,
      // contrastText: will be calculated to contrast with palette.primary.main
    },
    secondary: {
      light: '#0066ff',
      main: '#f7ce23',
      // dark: will be calculated from palette.secondary.main,
      contrastText: '#ffcc00',
    },
    // error: will use the default color
  },
});

class ChatNet extends Component {
  componentDidMount() {
    const { dispatch } = this.props;
    dispatch(initEnvironment());
  }

  render() {
    const { screenHeight, isMobile, screenWidth } = this.props;
    const layout = <MuiThemeProvider theme={theme}>
      <CssBaseline />
      <ErrorBoundary>
        {Account.username !== undefined ? <Conversation username={Account.username} /> : < Chatroom />}
      </ErrorBoundary>
    </MuiThemeProvider>;
    if (isMobile)
      return <div className="App" style={{ height: `${screenHeight}px`, width: `${screenWidth}px` }}>
        {layout}
      </div>

    return <div className="App" style={{ height: '100%' }} >
      {layout}
    </div>
  }
}


function mapStateToProps({ environment: { isMobile, screenHeight, screenWidth } }) {
  return {
    isMobile, screenHeight, screenWidth
  }
}

export default connect(mapStateToProps)(ChatNet);

```