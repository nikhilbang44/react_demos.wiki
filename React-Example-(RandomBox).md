`<body>
  <div id="app"></div>
  <script type="text/babel">
    class RandomBox extends React.Component {
      render() {
        const fontSize = Math.floor(Math.random() * 80) + 20;
        const backgroundColor = ['red', 'green', 'blue', 'black'][Math.floor(Math.random() * 4)];
        return (
          <div style={{
            fontSize: `${fontSize}px`,
            backgroundColor,
            color: 'white',
            display: 'flex',
            alignItems: 'center',
            justifyContent: 'center',
            height: '200px',
            width: '500px',
          }}>
            Random Box
          </div>
        );
      }
    }

    ReactDOM.render(<RandomBox />, document.getElementById('app'));
  </script>
</body>`