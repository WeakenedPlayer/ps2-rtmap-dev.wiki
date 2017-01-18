## Firebaseでの once に相当すること
subscribeで監視を開始する際に、Subscriptionオブジェクトを入手しておくと、監視が必要にならなくなった時にunsubscribeできる。
[参考: No documentation on using FirebaseRef #380](https://github.com/angular/angularfire2/issues/380)

    import { Subscription } from 'rxjs';
    ....
    let observer: FirebaseObjectObservable<any>;
    let subscriber: Subscription;
    observer = this.af.database.object( '/users/' + this.authState.uid );
    subscriber = observer.subscribe( (data) => {
    subscriber.unsubscribe();
      if( data.$value === null ) {
        let permission: User.Permission = new User.Permission( false, true );
        observer.set( permission );
      }
    });