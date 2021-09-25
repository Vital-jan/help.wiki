# timer example:
    const Test = () => {
	let value = 0;
	const [counter, setCounter] = useState(0);
	const setCounterValue = (value) => setCounter(value);
	useEffect(() => {
		const timer = setInterval(() => {
			value++;
			setCounterValue(value + 1);
			console.log(value);
		}, 500);
		return () => clearInterval(timer);
	}, []);
	return <div>{counter}</div>;
};