<script lang="ts">
  import { onMount } from "svelte";
  import {
    CLIENT_ID,
    BASE_URL,
    SMART_AUTH_URL,
    SMART_TOKEN_URL,
    REDIRECT_URI,
    CODE_VERIFIER_LOCAL_STORAGE_KEY,
  } from "./config";
  import axios from "axios";
  import pkceChallenge from "pkce-challenge";

  const genrateCodeChallenge = async () => {
    const { code_challenge, code_verifier } = await pkceChallenge();
    localStorage.setItem(CODE_VERIFIER_LOCAL_STORAGE_KEY, code_verifier);
    return code_challenge;
  };

  const generateRedirectUrl = (codeChallenge: string) => {
    const authorizationUrl = new URL(SMART_AUTH_URL);

    authorizationUrl.searchParams.set("client_id", CLIENT_ID);
    authorizationUrl.searchParams.set("scope", "openid fhirUser");
    authorizationUrl.searchParams.set("redirect_uri", REDIRECT_URI);
    authorizationUrl.searchParams.set("response_type", "code");
    authorizationUrl.searchParams.set("state", "123456");
    authorizationUrl.searchParams.set("aud", BASE_URL);

    authorizationUrl.searchParams.set("code_challenge", codeChallenge);
    authorizationUrl.searchParams.set("code_challenge_method", "S256");

    return authorizationUrl.href;
  };

  const makeTokenRequest = async (code: string, codeVerifier: string) => {
    const tokenRequestForm = new FormData();
    tokenRequestForm.set("grant_type", "authorization_code");
    tokenRequestForm.set("code", code);
    tokenRequestForm.set("redirect_uri", REDIRECT_URI);
    tokenRequestForm.set("client_id", CLIENT_ID);
    tokenRequestForm.set("code_verifier", codeVerifier);

    const response = await axios.postForm(SMART_TOKEN_URL, tokenRequestForm);
    console.log(response.data);
  };

  onMount(async () => {
    const code = new URL(window.location.href).searchParams.get("code");
    const codeVerifier = localStorage.getItem(CODE_VERIFIER_LOCAL_STORAGE_KEY);

    console.log("onMount: Code", code);
    console.log("onMount: codeVerifier", codeVerifier);

    if (code && codeVerifier) {
      console.log("onMount: Authorization code found in URL:", code);
      await makeTokenRequest(code, codeVerifier);
      localStorage.removeItem(CODE_VERIFIER_LOCAL_STORAGE_KEY);
    } else {
      console.log("onMount: No code found in URL");
    }
  });

  const initiateAuthorizationRequest = async () => {
    const codeChallenge = await genrateCodeChallenge();

    const redirectUrl = generateRedirectUrl(codeChallenge);
    console.log(redirectUrl);
  };
</script>

<main class="flex min-h-screen items-center justify-center bg-slate-900">
  <button
    class="rounded-full bg-emerald-500 px-8 py-4 text-lg font-semibold text-white shadow-lg transition-colors hover:bg-emerald-400 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-emerald-300"
    type="button"
    on:click={() => {
      initiateAuthorizationRequest();
    }}
  >
    Login in with Epic
  </button>
</main>
