# Configuración de Login y Rutas Protegidas

Esta documentación explica cómo implementar autenticación y protección de rutas en aplicaciones web modernas, con ejemplos prácticos y configuraciones esenciales.

---

## 1. Conceptos Básicos de Autenticación

### 1.1. ¿Qué es la Autenticación?
La autenticación es el proceso de verificar la identidad de un usuario. Los métodos más comunes incluyen:
- **JWT (JSON Web Tokens)**: Tokens que contienen información del usuario de forma segura
- **Sessions**: Almacenamiento del estado de autenticación en el servidor
- **OAuth**: Delegación de autenticación a proveedores externos (Google, GitHub, etc.)

### 1.2. ¿Qué son las Rutas Protegidas?
Las rutas protegidas son páginas o endpoints que requieren autenticación para ser accedidos. Sin autenticación válida, el usuario es redirigido al login.

---

## 2. Implementación con Next.js y NextAuth.js

### 2.1. Instalación de Dependencias
```bash
npm install next-auth
# o con pnpm
pnpm add next-auth
```

### 2.2. Configuración Básica de NextAuth.js

**Archivo: `pages/api/auth/[...nextauth].js` o `app/api/auth/[...nextauth]/route.js`**

```javascript
import NextAuth from 'next-auth'
import GoogleProvider from 'next-auth/providers/google'
import CredentialsProvider from 'next-auth/providers/credentials'

export default NextAuth({
  providers: [
    // Proveedor de Google
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    }),
    
    // Proveedor de credenciales (usuario/contraseña)
    CredentialsProvider({
      name: "credentials",
      credentials: {
        email: { label: "Email", type: "email" },
        password: { label: "Password", type: "password" }
      },
      async authorize(credentials) {
        // Aquí validarías las credenciales contra tu base de datos
        const user = await validateUser(credentials.email, credentials.password)
        
        if (user) {
          return {
            id: user.id,
            email: user.email,
            name: user.name,
          }
        }
        return null
      }
    })
  ],
  
  pages: {
    signIn: '/auth/signin',
    signOut: '/auth/signout',
    error: '/auth/error',
  },
  
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.role = user.role
      }
      return token
    },
    
    async session({ session, token }) {
      session.user.role = token.role
      return session
    }
  },
  
  session: {
    strategy: "jwt",
  },
  
  secret: process.env.NEXTAUTH_SECRET,
})
```

### 2.3. Variables de Entorno

**Archivo: `.env.local`**
```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=tu-secreto-super-seguro-aqui

# Google OAuth
GOOGLE_CLIENT_ID=tu-google-client-id
GOOGLE_CLIENT_SECRET=tu-google-client-secret

# Database (opcional)
DATABASE_URL=mongodb://localhost:27017/tu-app
```

---

## 3. Implementación de Rutas Protegidas

### 3.1. Middleware para Proteger Rutas

**Archivo: `middleware.js`**
```javascript
import { withAuth } from "next-auth/middleware"

export default withAuth(
  function middleware(req) {
    // Lógica adicional del middleware
    console.log("Token:", req.nextauth.token)
  },
  {
    callbacks: {
      authorized: ({ token, req }) => {
        // Verificar si el usuario está autenticado
        if (!token) return false
        
        // Verificar roles para rutas específicas
        if (req.nextUrl.pathname.startsWith("/admin")) {
          return token.role === "admin"
        }
        
        return true
      },
    },
  }
)

// Configurar qué rutas proteger
export const config = {
  matcher: [
    "/dashboard/:path*",
    "/profile/:path*",
    "/admin/:path*",
  ]
}
```

### 3.2. HOC (Higher-Order Component) para Proteger Páginas

**Archivo: `components/withAuth.js`**
```javascript
import { useSession } from 'next-auth/react'
import { useRouter } from 'next/router'
import { useEffect } from 'react'

const withAuth = (WrappedComponent, options = {}) => {
  return function AuthenticatedComponent(props) {
    const { data: session, status } = useSession()
    const router = useRouter()
    
    useEffect(() => {
      if (status === 'loading') return // Aún cargando
      
      if (!session) {
        router.push('/auth/signin')
        return
      }
      
      // Verificar roles si es necesario
      if (options.requiredRole && session.user.role !== options.requiredRole) {
        router.push('/unauthorized')
        return
      }
    }, [session, status, router])
    
    if (status === 'loading') {
      return <div>Cargando...</div>
    }
    
    if (!session) {
      return null
    }
    
    return <WrappedComponent {...props} />
  }
}

export default withAuth
```

### 3.3. Hook Personalizado para Autenticación

**Archivo: `hooks/useAuth.js`**
```javascript
import { useSession, signIn, signOut } from 'next-auth/react'
import { useRouter } from 'next/router'

export const useAuth = (options = {}) => {
  const { data: session, status } = useSession()
  const router = useRouter()
  
  const login = async (provider = 'credentials', credentials = {}) => {
    const result = await signIn(provider, {
      ...credentials,
      redirect: false,
    })
    
    if (result?.ok) {
      router.push(options.redirectTo || '/dashboard')
    }
    
    return result
  }
  
  const logout = async () => {
    await signOut({
      redirect: false,
    })
    router.push('/auth/signin')
  }
  
  const requireAuth = () => {
    if (status === 'loading') return false
    
    if (!session) {
      router.push('/auth/signin')
      return false
    }
    
    return true
  }
  
  return {
    user: session?.user,
    isAuthenticated: !!session,
    isLoading: status === 'loading',
    login,
    logout,
    requireAuth,
  }
}
```

---

## 4. Componentes de UI

### 4.1. Componente de Login

**Archivo: `components/LoginForm.js`**
```javascript
import { useState } from 'react'
import { signIn, getSession } from 'next-auth/react'
import { useRouter } from 'next/router'

const LoginForm = () => {
  const [credentials, setCredentials] = useState({
    email: '',
    password: ''
  })
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState('')
  const router = useRouter()
  
  const handleSubmit = async (e) => {
    e.preventDefault()
    setLoading(true)
    setError('')
    
    try {
      const result = await signIn('credentials', {
        email: credentials.email,
        password: credentials.password,
        redirect: false,
      })
      
      if (result?.error) {
        setError('Credenciales inválidas')
      } else {
        router.push('/dashboard')
      }
    } catch (err) {
      setError('Error al iniciar sesión')
    } finally {
      setLoading(false)
    }
  }
  
  return (
    <form onSubmit={handleSubmit} className="max-w-md mx-auto">
      <div className="mb-4">
        <label htmlFor="email" className="block mb-2">Email:</label>
        <input
          type="email"
          id="email"
          value={credentials.email}
          onChange={(e) => setCredentials({...credentials, email: e.target.value})}
          className="w-full px-3 py-2 border rounded"
          required
        />
      </div>
      
      <div className="mb-4">
        <label htmlFor="password" className="block mb-2">Contraseña:</label>
        <input
          type="password"
          id="password"
          value={credentials.password}
          onChange={(e) => setCredentials({...credentials, password: e.target.value})}
          className="w-full px-3 py-2 border rounded"
          required
        />
      </div>
      
      {error && (
        <div className="mb-4 text-red-600">{error}</div>
      )}
      
      <button
        type="submit"
        disabled={loading}
        className="w-full bg-blue-500 text-white py-2 rounded hover:bg-blue-600 disabled:opacity-50"
      >
        {loading ? 'Iniciando sesión...' : 'Iniciar Sesión'}
      </button>
      
      <div className="mt-4">
        <button
          type="button"
          onClick={() => signIn('google')}
          className="w-full bg-red-500 text-white py-2 rounded hover:bg-red-600"
        >
          Iniciar sesión con Google
        </button>
      </div>
    </form>
  )
}

export default LoginForm
```

### 4.2. Componente de Navegación con Autenticación

**Archivo: `components/Navbar.js`**
```javascript
import { useSession, signOut } from 'next-auth/react'
import Link from 'next/link'

const Navbar = () => {
  const { data: session } = useSession()
  
  return (
    <nav className="bg-blue-600 text-white p-4">
      <div className="container mx-auto flex justify-between items-center">
        <Link href="/" className="text-xl font-bold">
          Mi App
        </Link>
        
        <div className="flex items-center space-x-4">
          {session ? (
            <>
              <span>Hola, {session.user.name || session.user.email}</span>
              <Link href="/dashboard" className="hover:underline">
                Dashboard
              </Link>
              <Link href="/profile" className="hover:underline">
                Perfil
              </Link>
              <button
                onClick={() => signOut()}
                className="bg-red-500 px-3 py-1 rounded hover:bg-red-600"
              >
                Cerrar Sesión
              </button>
            </>
          ) : (
            <>
              <Link href="/auth/signin" className="hover:underline">
                Iniciar Sesión
              </Link>
              <Link href="/auth/signup" className="bg-green-500 px-3 py-1 rounded hover:bg-green-600">
                Registrarse
              </Link>
            </>
          )}
        </div>
      </div>
    </nav>
  )
}

export default Navbar
```

---

## 5. Configuración del Provider

### 5.1. App Layout con SessionProvider

**Archivo: `pages/_app.js` o `app/layout.js`**
```javascript
import { SessionProvider } from 'next-auth/react'
import '../styles/globals.css'

function MyApp({ Component, pageProps: { session, ...pageProps } }) {
  return (
    <SessionProvider session={session}>
      <Component {...pageProps} />
    </SessionProvider>
  )
}

export default MyApp
```

---

## 6. Ejemplos de Uso

### 6.1. Página Protegida Simple
```javascript
// pages/dashboard.js
import { useSession, getSession } from 'next-auth/react'
import { useRouter } from 'next/router'
import { useEffect } from 'react'

const Dashboard = () => {
  const { data: session, status } = useSession()
  const router = useRouter()
  
  useEffect(() => {
    if (status === 'loading') return
    if (!session) router.push('/auth/signin')
  }, [session, status, router])
  
  if (status === 'loading') return <div>Cargando...</div>
  if (!session) return null
  
  return (
    <div>
      <h1>Dashboard</h1>
      <p>Bienvenido, {session.user.name}!</p>
    </div>
  )
}

export default Dashboard
```

### 6.2. Página con HOC
```javascript
// pages/profile.js
import withAuth from '../components/withAuth'

const Profile = () => {
  return (
    <div>
      <h1>Mi Perfil</h1>
      <p>Esta página está protegida</p>
    </div>
  )
}

export default withAuth(Profile)
```

### 6.3. Página de Admin con Verificación de Rol
```javascript
// pages/admin.js
import withAuth from '../components/withAuth'

const AdminPanel = () => {
  return (
    <div>
      <h1>Panel de Administración</h1>
      <p>Solo para administradores</p>
    </div>
  )
}

export default withAuth(AdminPanel, { requiredRole: 'admin' })
```

---

## 7. Mejores Prácticas

### 7.1. Seguridad
- Siempre usa HTTPS en producción
- Mantén los secretos seguros y rotativos
- Implementa rate limiting en endpoints de autenticación
- Valida y sanitiza todas las entradas

### 7.2. UX/UI
- Proporciona feedback claro sobre el estado de autenticación
- Implementa loading states durante la autenticación
- Redirige a los usuarios apropiadamente después del login/logout
- Maneja errores de manera elegante

### 7.3. Performance
- Usa Server-Side Rendering (SSR) para páginas de login cuando sea apropiado
- Implementa lazy loading para componentes protegidos
- Considera el caching de sesiones

---

¡Con esta configuración tendrás un sistema de autenticación robusto y rutas protegidas funcionando correctamente!